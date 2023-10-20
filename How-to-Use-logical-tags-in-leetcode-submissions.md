Welcome to the leet-classifier wiki!
#Instructions to Use

## LeetCode Submission Tags

To use our leetcode effectively, follow these guidelines for adding tags to your LeetCode submissions.

- In the comment section of your code, add the following tags in any order:

    -  **Tag**: Let's say in the problem logically we did prefixsum first and twopointers next,the format would be `#lct:prefixsum,twopointers;` Note: tags are separated by comma and colon(;) at the end.
    - `#lcd:E1`: This tag specifies the LeetCode problem identifier, where 'E1' represents the easy level1.

Example:
```python
# Example LeetCode submission code with tags
class Solution:
    def minProcessingTime(self, processorTime: List[int], tasks: List[int]) -> int:
        #lct: sorting;
        #lcd: E1;
        processorTime.sort()
        tasks.sort()
        j = 0
        ans = 0
        for i in range(len(tasks)-1,-1,-4):
            ans = max(ans,tasks[i]+processorTime[j])
            j+=1
            
        return ans
```
