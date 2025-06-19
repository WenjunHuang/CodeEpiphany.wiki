Some LeetCodeCN questions may have discrepancies between the test cases returned by the API and those shown in the problem description. For example, in 'LCP14 切分数组', the API returns:​​
"exampleTestcaseList": ["[2,3,3,2,3,3]", "[2]"]
​but the problem description displays​​
```
示例 1：
输入：nums = [2,3,3,2,3,3]
输出：2
解释：最优切割为 [2,3,3,2] 和 [3,3] 。第一个子数组头尾数字的最大公约数为 2 ，第二个子数组头尾数字的最大公约数为 3 。

示例 2：
输入：nums = [2,3,5,7]
输出：4
解释：只有一种可行的切割：[2], [3], [5], [7]
```
Additionally, some test cases may have a different order.The plugin cannot handle these discrepancies.
