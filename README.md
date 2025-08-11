# Two Sum - LeetCode

-> Problem Link: [LeetCode #1 - Two Sum]([https://leetcode.com/problems/two-sum/](https://leetcode.com/problems/two-sum/submissions/1730757712/))

-> Problem Description

Given an array of integers `nums` and an integer `target`, return **indices of the two numbers** such that they add up to `target`.

You may assume that each input has exactly one solution, and you may not use the same element twice.

-> Example:
Input: nums = [2,7,11,15], target = 9
Output: [0,1]


-> Solution (C++ - O(n) Time Complexity)

class Solution{
public:
    vector<int> twoSum(vector<int>& nums, int target){
        unordered_map<int, int>map;
        for(int i=0; i<nums.size(); ++i){
            int complement = target - nums[i];
            if (map.find(complement) != map.end()){
                return{map[complement],i};
            }
            map[nums[i]]=i;
        }
        return{};
    }
};
