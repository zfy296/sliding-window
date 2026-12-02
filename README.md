# 滑动窗口模板：最长、最短和固定大小问题的一个骨架（包括负数何时使其失效，以及 AlgoMonster 是否值得购买）

如果一道题要求在某些规则下寻找最长、最短或最佳连续子数组或子字符串，那么首先写下滑动窗口模板：每次增长右边界一个元素，使用 `while` 循环收缩左边界直到窗口有效，然后记录答案。每个元素进入窗口一次且离开一次，因此整个过程的时间复杂度为 `O(n)`，而通过检查每个子数组来暴力破解则需要 `O(n²)`。本文将为你提供一个骨架，提供告诉你在哪里记录答案的措辞到变体对照表，列举导致你的解决方案通过示例但在第三个测试点失败的 Bug，介绍负数导致模板完全停止应用的情况，如果你更希望学习模式而不是在博客文章中重新构建它们，本文还会提供关于 `AlgoMonster` 的简短、经过价格核验的介绍。

> **快速判断：** 如果你正在准备编程面试，并且一直在将每道新题目重新推导为临时问题，那么优先模式的课程比刷题库更有用。`AlgoMonster Pro` 是对应产品：其定价页将 `Pro Annual` 标价为 $99/年（其自身的博客显示为 $119，所以请将该数字视为当天的价格），且 `Pro Lifetime` 最近以 $189 的促销价展示。没有月度选项，也没有公布退款政策，所以请先尝试免费计划。👉 [Check AlgoMonster's current Pro pricing](https://algo.monster/subscribe?fpr=li69)

## 可变窗口模板

右边界在外层循环中向前移动；当规则失效时，内层 `while` 循环推动左边界直到窗口再次有效。有三个槽位需要填充：扩展（expand）、收缩（shrink）、记录（record）。

python
def sliding_window(items):
    left = 0
    state = ...                       # sum, counts, whatever the rule needs
    best = 0
    for right, x in enumerate(items):
        # 1. Expand: add x to state (always exactly one element)
        while window_is_invalid(state):
            # 2. Shrink: remove items[left] from state
            left += 1
        # 3. Record: the window is valid by construction here
        best = max(best, right - left + 1)
    return best


步骤 1 到 3 的顺序是一个经过检验的设计：收缩循环结束后，窗口*保证*是有效的，所以此时记录 `longest` 窗口答案是安全的。唯一棘手的部分是第 3 步，接下来会讲到。

## 记录答案的一行决定论

**对于 `longest` 类型问题，在收缩循环之后记录；对于 `shortest` 类型问题，在收缩循环内部记录。** 同样的模板，移动了一行，就是完全不同的一系列问题。对于最短窗口，一个有效的窗口通常仍然可以进一步收紧，所以在移出元素之前，你在循环内部测量它；最后一个有效状态就是答案。

这是两个变体，背靠背排列，除了那一行之外几乎相同。

最长子字符串，无重复字符 (LC 3)，在收缩循环*之后*记录：

python
def lengthOfLongestSubstring(s: str) -> int:
    count = {}
    left = best = 0
    for right, ch in enumerate(s):
        count[ch] = count.get(ch, 0) + 1
        while count[ch] > 1:              # shrink while the window is invalid
            count[s[left]] -= 1
            left += 1
        best = max(best, right - left + 1)  # longest: after the loop
    return best


长度最小的子数组 (LC 209)，在收缩循环*内部*记录：

python
def minSubArrayLen(target: int, nums: list[int]) -> int:
    left = total = 0
    best = float("inf")
    for right, x in enumerate(nums):
        total += x
        while total >= target:
            best = min(best, right - left + 1)  # shortest: inside the loop
            total -= nums[left]
            left += 1
    return 0 if best == float("inf") else best


第三个变体是固定大小的窗口，长度 `k` 是给定的。那里不需要收缩条件，但当聚合值不可逆时，例如每个窗口的最大值 (LC 239)，标准技巧是单调双端队列 (`deque`)，因为最大值无法像求和那样通过减去离开的元素来撤销：

python
from collections import deque

def maxSlidingWindow(nums: list[int], k: int) -> list[int]:
    result, window = [], deque()          # indices, decreasing values
    for i, num in enumerate(nums):
        while window and window[0] <= i - k:
            window.popleft()              # index left the window
        while window and nums[window[-1]] < num:
            window.pop()                  # smaller values can never be a max
        window.append(i)
        if i >= k - 1:
            result.append(nums[window[0]])
    return result


## 题目措辞告诉你要使用哪种变体

| The problem says | Window type | What changes |
| --- | --- | --- |
| "subarray of size k" / "every window of length k" | 固定大小 | 无收缩条件；更新两端 |
| "longest ... such that ..." | 可变 | 收缩循环后记录 |
| "shortest / minimum window containing ..." | 可变 | 收缩循环内记录 |
| "at most K ..." | 可变 | 在约束维度上收缩 |
| "exactly K ..." | 可变 | 两次 `at-most` 运行：`atMost(K) − atMost(K−1)` |
| "number of subarrays where ..." | 可变 | 每一步添加 `right − left + 1` |
| "maximum/minimum in each window" | 固定 + 单调双端队列 | `max` 不可逆 |
| 非负数组，"sum at least / at most X" | 可变 | `sum` 随长度单调 |
| 带有负数的数组，"sum equals k" | **不是窗口问题** | 前缀和 + 哈希表 |

有两个条目值得展开说明。首先是精确 `K` 技巧：`exactly K` 不满足单调性，因此单一的收缩条件永远无法恢复它，但两个 `at-most` 计数的差却可以。带有 `K` 个不同整数的子数组 (LC 992) 完全因为这种重新表述而被评为 `Hard`；代码本身就是 `at-most` 模板运行了两次。其次是最小窗口子字符串 (LC 76)，这是最常暴露出死记硬背解决方案的题目：它需要在收缩循环内部进行记录，*并且*需要一个能够处理 `t` 中重复字符的有效性检查，其中负计数是正确语义（它们编码了盈余）。

## 负数何时打破模板

在信任它之前，用两个元素测试任何约束：取一个有效的窗口，从一端删除某项，然后询问它是否*必须*仍然有效。`"At most K distinct"`：删除一个字符，不同计数只能减少。`"Sum ≥ target over non-negative numbers"`：删除一个元素，`sum` 只能减少。两者都是向下封闭的，所以收缩是安全的。`"Sum ≥ target with negatives allowed"`：删除一个 `-5` 会*提高* `sum`，因此无效的窗口不会告诉你任何关于该往哪个方向移动的信息。

这种失败就是为什么 LC 209 的后续问题（“如果数组包含负数怎么办？”）的预期答案是收缩论证崩溃，而不是一个修补过的循环。对于带有 `sum` 至少为 `K` 的最短子数组 (LC 862)，切换到前缀和加上单调双端队列：

python
from collections import deque

def shortestSubarray(nums: list[int], k: int) -> int:
    prefix = [0]
    for x in nums:
        prefix.append(prefix[-1] + x)
    dq = deque()                          # indices with increasing prefix sums
    best = float("inf")
    for i, p in enumerate(prefix):
        while dq and p - prefix[dq[0]] >= k:
            best = min(best, i - dq.popleft())
        while dq and prefix[dq[-1]] >= p:
            dq.pop()
        dq.append(i)
    return -1 if best == float("inf") else best


在面试中大声说出边界比快速解决简单版本更有价值。

## 导致“示例通过，第三个测试点失败”的五个 Bug

1. **在错误的条件下收缩。** 对于 `longest` 问题，在窗口*无效*时收缩。一旦变得有效就收缩会得到最短的窗口：代码可以运行，返回一个合理的数字，并回答了一个不同的问题。
2. **在错误的地方记录。** 最短问题在循环内，最长问题在循环后。这一行是解决方案在样本输入上正确但在第三个测试点上错误的最常见原因。
3. **混淆映射的大小和映射的值。** 在 LC 76 中，负计数是正确的，代表盈余；在至多 `K` 个不同字符中，计数达到零必须删除键，否则 `len(count)` 会错误地显示窗口。这是来自同一混淆的两个相反的 Bug。
4. **重新计算聚合值。** 它通过了小测试，并将 `O(n·k)` 带了回来。对于计数问题，潜在的版本更糟：每一步比较两个频率表会悄悄添加一个字母表因子，将 `O(n)` 变成 `O(n·Σ)`。维护标量，例如缺失计数、匹配计数或 `len(count)`。
5. **差一错误 (off-by-one) 和从不移动的 `left`。** 窗口长度是 `right - left + 1`，两端都包含；在文件顶部写一次，不要再重新推导它。在收缩分支中，`left += 1` 必须是无条件的，否则你得到一个瞬间无限循环。

## 从一个模板到学习所有的模板：AlgoMonster

一个模板可以解决这里的问题，但面试不会只考滑动窗口。`AlgoMonster` 整个方法都建立在你刚刚阅读的结构之上：一个大约 48 个可重用模板的库（`Sliding Window` 就是其中之一），一个将任何新问题映射到其模式的流程图 (`Flowchart`)，以及一个精选的 300 道题集，旨在教授这些模式，而不是随机刷 3,000 道题。实践部分通过推理验证你的模式选择（正如独立评测所确认的，选择 `Sliding Window` 会解释为什么它是合适的），让你针对自定义输入测试解决方案，并包含 `Speedrun` 练习、`Blind 75` 和 `top-50` 列表、AI 助教以及 `Discord` 社区。付费计划添加了公司特定题库以及 `LLD`、`LLM` 基础和 `Agentic Workflows` 课程。

以下是完整计划概览，价格截至撰写本文：

| Plan | Price & billing | What's included | Link |
| --- | --- | --- | --- |
| Free | $0 | 有限的课程，足以判断教学风格是否适合你 | [Try the free plan](https://algo.monster?fpr=li69) |
| Pro Annual | $99/year on the pricing page (its own blog shows $119) | 所有 `Pro` 内容：`Core Patterns`、公司题库、AI 编程面试、`LLD`、基础、`LLM`、`Agentic Workflows` | [Get Pro Annual at the current price](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | ~$189 promotional (October 2026) | 年度计划中的所有内容，加上终身更新 | [Get Pro Lifetime](https://algo.monster/special-offer?fpr=li69) |

在点击之前，有四个已核实的限制：

- **没有月度计划。** 完全访问权限意味着预先支付至少一年费用。
- **价格波动。** 两份付费计划都显示了带有“限时”措辞且没有公布结束日期的 50% 折扣，而 2026 年 3 月的第三方细分将 `Pro Yearly` 定价为 $119–$299，`Lifetime` 定价为 $459。将任何数字视为当天的价格。
- **没有公布退款政策。** 这就是为什么在支付任何费用之前应该先做免费计划。
- **并非所有内容都包含在内。** 合作伙伴课程如 `Quant SWE Interview Prep` 需要单独购买，且会员仅能获得真人训练营的折扣。

它适合谁：初学者或自学开发者，他们在基础课程有意义之前需要它；任何更喜欢文字、图表、浏览器内 `IDE` 和 AI 解释而不是视频教程的人；以及任何宁愿支付一次终身费用也不愿担心续费的人。它不适合那些已经能独立解决 `mediums` 问题的人，也不适合那些面试在两三周内、没有时间完成课程的人。👉 [Compare the Pro plans and current discount](https://algo.monster/subscribe?fpr=li69)

## 常见问题

**我是背下所有变体，还是只背骨架？** 只背骨架，加上三个依赖于它的东西：记录位置规则、向下封闭测试，以及固定大小情况下的双端队列异常。你今天写的每个变体都可以从那一骨架中推导出来，这也是为什么五个 bug 列表比第二个模板能给你带来更多收益的原因。

**为什么 `left` 用 `while` 而不是 `if`？** 一个进入窗口的元素可能会强制驱逐多个元素。如果使用 `if`，收缩一个元素就停止了，窗口可能仍然是无效的，你的不变量就会悄无声息地断裂。

**`AlgoMonster` 真的有滑动窗口模块吗？** 是的，它不仅仅是名称上的匹配。`Sliding Window` 是模板库中大约 48 个模式之一，流程图将符合条件的问题路由到它，实践流程验证你的模式选择并给出推理。这与本文的结构相同，只是封装了反馈循环。

**如果我下周就要面试了怎么办？** 跳过课程。在这个页面上进行练习：在一个下午内，使用变体表对 LC 3、76、209、239 和 862 进行冷启动解题，并把 bug 列表贴在显示器上。课程的价值来自于几周内积累的模式流畅度，而不是一夜之间。

## 按情况选择

- **面试临近，模板准备是瓶颈：** 使用本页，免费。
- **一直在重新推导模式，且距离面试还有几个月：** 从免费计划开始，如果这种文本和模板风格适合你，那么 `Pro Annual` ($99/年) 是适合大多数人的选择。
- **讨厌续费，并希望支付一次然后完成：** `Pro Lifetime` 最近售价 $189，但请在结账时再次核对，因为促销活动会变动，且没有退款作为兜底。👉 [Start with the free lessons, then decide on Pro](https://algo.monster?fpr=li69)
