# 如何给 OpenCV 贡献代码（提交 Pull Request）

本文档详细介绍如何向 OpenCV 开源仓库提交 Pull Request（PR），包括从准备到提交的完整流程。

---

## 一、前置准备

### 1.1 注册 GitHub 账号

如果还没有 GitHub 账号，请先在 https://github.com 注册。

### 1.2 Fork 仓库

1. 访问 OpenCV 主仓库：https://github.com/opencv/opencv
2. 点击右上角的 **Fork** 按钮，将仓库 Fork 到自己的 GitHub 账号下

> 如果你要贡献的代码属于 `opencv_contrib` 模块，则需要 Fork https://github.com/opencv/opencv_contrib

### 1.3 克隆代码到本地

```bash
git clone https://github.com/<你的用户名>/opencv.git
cd opencv
```

### 1.4 添加上游远程仓库

```bash
git remote add upstream https://github.com/opencv/opencv.git
```

### 1.5 安装 pre-commit 钩子（防止提交空白错误）

```bash
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit
```

---

## 二、选择正确的基础分支

OpenCV 有多个分支，选择正确的分支非常重要：

| 分支 | 用途 |
|------|------|
| `4.x` | 当前稳定版本的 bug 修复和新功能（**最常用的 PR 目标分支**） |
| `5.x` | 下一大版本的开发分支 |
| `3.4` | 旧版本的仅 bug 修复（不再接受新功能） |

大多数 ARM NEON 优化 PR 应该提交到 `4.x` 分支。

```bash
git checkout 4.x
git pull upstream 4.x
```

---

## 三、创建特性分支

**永远不要直接在 `4.x` 分支上开发**，始终创建新的特性分支：

```bash
git checkout -b feat/aarch64-neon-transform-opt 4.x
```

分支命名建议：
- `feat/` 前缀表示新功能
- `fix/` 前缀表示 bug 修复
- `perf/` 前缀表示性能优化

---

## 四、编写代码

### 4.1 遵循 OpenCV 编码规范

OpenCV 有严格的编码规范，详见 [Coding Style Guide](https://github.com/opencv/opencv/wiki/Coding_Style_Guide)。关键要点：

#### 4.1.1 文件规范
- 文件名全部小写
- C++ 头文件使用 `.hpp` 扩展名
- 实现文件使用 `.cpp` 扩展名
- 每个源文件必须以许可证头开头：
  ```cpp
  // This file is part of OpenCV project.
  // It is subject to the license terms in the LICENSE file found in the top-level directory
  // of this distribution and at http://opencv.org/license.html.
  ```
- 源文件必须先包含 `precomp.hpp`

#### 4.1.2 命名规范
- 类名以大写字母开头：`MyClass`
- 函数/方法名以小写字母开头：`myFunction`
- 宏和枚举常量全大写：`CV_NEON`, `CV_SIMD128`
- 公共 API 必须标记 `CV_EXPORTS` 或 `CV_EXPORTS_W`

#### 4.1.3 代码布局
- 缩进使用 4 个空格（**不使用 Tab**）
- 代码行不超过 100 个字符
- 只允许英文（ASCII），不允许中文或其他语言注释
- 大括号风格（推荐）：
  ```cpp
  if (condition)
  {
      // ...
  }
  else
  {
      // ...
  }
  ```

#### 4.1.4 可移植性要求
- **禁止使用内联汇编**（inline assembly）
- **禁止使用 OpenMP**（`#pragma omp`），使用 OpenCV 的 `parallel_for_` 代替
- **禁止使用平台特定关键字**，如 `__stdcall`、`__inline`
- 代码必须跨平台兼容（Windows/Linux/macOS）
- 使用 OpenCV 宏代替编译器特定构造：`CV_INLINE`、`int64` 等

### 4.2 ARM NEON 算子实现规范

#### 4.2.1 推荐方式：Universal Intrinsics + CPU Dispatch

这是 OpenCV 现代化的算子实现方式，一份代码同时覆盖 x86（SSE/AVX）和 ARM（NEON）平台。

**文件组织：**
```
modules/core/src/
├── <name>.simd.hpp              ← 算法内核（使用 Universal Intrinsics）
├── <name>.simd_declarations.hpp ← 自动生成
└── <name>.dispatch.cpp          ← 运行时派发入口
```

**示例（.simd.hpp）：**
```cpp
namespace cv {
CV_CPU_OPTIMIZATION_NAMESPACE_BEGIN

void myFunction_u8(const uchar* src, int len);

#ifndef CV_CPU_OPTIMIZATION_DECLARATIONS_ONLY

void myFunction_u8(const uchar* src, int len)
{
    v_uint32 v_sum = vx_setzero_u32();
    int i = 0;
    for (; i <= len - VTraits<v_uint8>::vlanes(); i += VTraits<v_uint8>::vlanes())
    {
        v_uint8 v_src = vx_load(src + i);
        // ... 使用 Universal Intrinsics 编写算法
    }
    // 标量尾循环
    for (; i < len; i++)
    {
        // ...
    }
}

#endif // CV_CPU_OPTIMIZATION_DECLARATIONS_ONLY
CV_CPU_OPTIMIZATION_NAMESPACE_END
} // namespace cv
```

**示例（.dispatch.cpp）：**
```cpp
#include "precomp.hpp"
#include "myFunction.simd.hpp"
#include "myFunction.simd_declarations.hpp"

namespace cv {

void myFunction(InputArray _src)
{
    CV_CPU_DISPATCH(myFunction_u8, (src.ptr<uchar>(), (int)src.total()),
        CV_CPU_DISPATCH_MODES_ALL);
}

} // namespace cv
```

#### 4.2.2 直接 NEON Intrinsics 方式（仅用于需要极致优化的场景）

当 Universal Intrinsics 无法表达某些 AArch64 专有指令时，可以使用直接 NEON intrinsics，但必须：

1. 使用 `#if CV_NEON` 守卫（AArch64 专用代码用 `#if CV_NEON && defined(__aarch64__)`）
2. 不使用内联汇编，用标准 NEON intrinsics 代替
3. 提供非 NEON 平台的 fallback 路径

```cpp
#if CV_NEON && defined(__aarch64__)
    // AArch64 NEON 优化实现
    // 使用标准 NEON intrinsics，不使用内联汇编
#else
    // 通用实现（fallback）
#endif
```

#### 4.2.3 AArch64 特性级别

| 特性 | CMake 标志 | 宏 | 说明 |
|------|-----------|-----|------|
| NEON | 默认启用（baseline） | `CV_NEON` | AArch64 始终可用 |
| FP16 | `-march=armv8.2-a+fp16` | `CV_NEON_FP16` | 半精度浮点 |
| DOTPROD | `-march=armv8.2-a+dotprod` | `CV_NEON_DOTPROD` | 点积指令 |
| BF16 | `-march=armv8.2-a+bf16` | `CV_NEON_BF16` | BFloat16 |

### 4.3 并行处理规范

**禁止使用 OpenMP**（`#pragma omp`），必须使用 OpenCV 的 `parallel_for_`：

```cpp
// 错误 ❌
#pragma omp parallel for num_threads(4)
for (int i = 0; i < n; i++) { ... }

// 正确 ✅
class MyParallelBody : public cv::ParallelLoopBody
{
public:
    MyParallelBody(const uchar* src, uchar* dst, int width)
        : src_(src), dst_(dst), width_(width) {}

    void operator()(const cv::Range& range) const CV_OVERRIDE
    {
        for (int y = range.start; y < range.end; y++)
        {
            // 处理第 y 行
        }
    }
private:
    const uchar* src_;
    uchar* dst_;
    int width_;
};

MyParallelBody body(src, dst, width);
cv::parallel_for_(cv::Range(0, height), body);
```

### 4.4 环境变量读取

使用 OpenCV 内置的配置参数工具，不要自定义 `getenv` 封装：

```cpp
#include "opencv2/core/utils/configuration.private.hpp"

// 读取整数环境变量
int threads = (int)cv::utils::getConfigurationParameterSizeT("OPENCV_MY_THREADS", 4);

// 读取布尔环境变量
bool enable_opt = cv::utils::getConfigurationParameterBool("OPENCV_MY_OPT", true);

// 读取字符串环境变量
std::string path = cv::utils::getConfigurationParameterString("OPENCV_MY_PATH", "");
```

环境变量命名必须以 `OPENCV_` 开头。

---

## 五、编译和测试

### 5.1 编译

```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_TESTS=ON \
      -DBUILD_PERF_TESTS=ON \
      ..
make -j$(nproc)
```

### 5.2 运行测试

```bash
# 设置测试数据路径
export OPENCV_TEST_DATA_PATH=<path_to_opencv_extra>/testdata

# 运行 core 模块测试
./bin/opencv_test_core

# 运行特定测试
./bin/opencv_test_core --gtest_filter=*transform*
```

### 5.3 运行性能测试

如果你的 PR 涉及性能优化，**必须**提供性能测试数据：

```bash
./bin/opencv_perf_core --gtest_filter=*transform*
```

---

## 六、提交代码

### 6.1 检查变更

```bash
# 查看修改的文件
git status

# 查看具体变更
git diff

# 检查空白错误
git diff --check
```

### 6.2 提交

```bash
git add <修改的文件>
git commit -s
```

**重要**：`-s` 参数会自动添加 `Signed-off-by:` 行，表示你同意 OpenCV 的 Apache 2.0 许可证。

提交信息格式建议：
```
模块: 简短描述

详细说明（可选）
```

示例：
```
core: add AArch64 NEON optimization for transform_8u 3-channel case

Add NEON intrinsics implementation for the 3-channel 8-bit unsigned
integer transform operation on AArch64 platforms. The optimization
uses vld3q_u8/vst3q_u8 for efficient 3-channel load/store and
vmlal_n_s16 for multiply-accumulate operations.
```

### 6.3 避免无意义提交

不要包含 "oops" 提交（仅修复前一个提交错误的提交）。如果有，请在提交 PR 前使用 `git rebase -i` 合并：

```bash
git rebase -i HEAD~3  # 合并最近3个提交
```

---

## 七、提交 Pull Request

### 7.1 推送到你的 Fork

```bash
git push origin feat/aarch64-neon-transform-opt
```

### 7.2 在 GitHub 上创建 PR

1. 访问你 Fork 的 GitHub 页面
2. 点击 **Pull requests** → **New pull request**
3. 选择正确的 base 分支（通常是 `opencv:4.x`）
4. 填写 PR 标题和描述

### 7.3 PR 描述模板

```markdown
## 描述
简要描述此 PR 的目的和实现方式。

## 修改内容
- 文件1: 修改说明
- 文件2: 修改说明

## 测试
- [x] 编译通过（AArch64 平台）
- [x] 运行 `opencv_test_core` 通过
- [x] 性能测试显示 XX% 提升

## 性能数据
| 操作 | 修改前 | 修改后 | 提升 |
|------|--------|--------|------|
| transform 3ch 1080p | X ms | Y ms | Z% |

## 关联 Issue
Resolves #XXXX（如果有关联的 Issue）
```

---

## 八、PR 审查流程

### 8.1 自动化测试

提交 PR 后，OpenCV 的 CI 系统会自动运行测试：
- GitHub Actions：https://github.com/opencv/opencv/actions
- BuildBot：http://pullrequest.opencv.org

如果任何构建失败，你需要修复问题并推送到同一分支。

### 8.2 代码审查

1. OpenCV 开发者会审查你的代码
2. 审查者可能会要求修改，请及时响应
3. 常见审查意见：
   - 编码风格问题
   - 缺少测试
   - 缺少文档
   - 性能回归
   - 可移植性问题

### 8.3 获得批准

当审查者满意后，会给出 👍 或 shipit 表情，表示可以合并。

---

## 九、常见问题

### Q1: 我被要求修改目标分支，怎么办？

使用 `git cherry-pick` 将提交移到正确的分支：
```bash
git checkout -b new-branch upstream/4.x
git cherry-pick <commit-hash>
git push origin new-branch -f
```
然后在 GitHub 上修改 PR 的 base 分支。

### Q2: 如何处理空白错误？

```bash
git diff --check  # 检查空白错误
# 修复后重新提交
```

### Q3: PR 需要添加测试吗？

**是的**。新功能必须添加测试：
- 精度测试：放在 `modules/<module>/test/` 目录
- 性能测试：放在 `modules/<module>/perf/` 目录

### Q4: PR 需要添加文档吗？

**是的**。新公共 API 必须添加 Doxygen 格式的文档注释。

### Q5: 如何更新 PR？

只需推送到同一分支即可，不需要关闭并重新创建 PR：
```bash
git push origin feat/aarch64-neon-transform-opt
```

---

## 十、参考链接

- [OpenCV 贡献指南](https://github.com/opencv/opencv/wiki/How_to_contribute)
- [OpenCV 编码风格指南](https://github.com/opencv/opencv/wiki/Coding_Style_Guide)
- [OpenCV 分支策略](https://github.com/opencv/opencv/wiki/Branches)
- [OpenCV 性能测试指南](https://github.com/opencv/opencv/wiki/HowToUsePerfTests)
- [OpenCV 编写性能测试](https://github.com/opencv/opencv/wiki/HowToWritePerfTests)
- [OpenCV 文档编写](https://docs.opencv.org/master/d4/db1/tutorial_documentation.html)
