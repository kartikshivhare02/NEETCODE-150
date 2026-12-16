# 125. Valid Palindrome

A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.
Given a string s, return true if it is a palindrome, or false otherwise.

 
    class Solution {
    public:
 
    bool isPalindrome(string s) {
        int l = 0;
        int r = s.size()-1;
        
        while(l<r){
          if(!isalnum(s[l])) {
                l++;
            }
            else if (!isalnum(s[r])) {
                r--;
            }
           else{
              if((tolower(s[l]) != tolower(s[r]))){
                return false;
              } 
               l++;
               r--;
           }
       }
       return true;
    }};


# 167. Two Sum II - Input Array Is Sorted 
#You are given a 1-indexed array of integers numbers that is already sorted in non-decreasing order.
Find two numbers such that they add up to a specific target number. Let these two numbers be numbers[index1] and numbers[index2] where 1 <= index1 < index2 <= numbers.length.
Return the indices of the two numbers index1 and index2 as an integer array [index1, index2] of length 2.
The tests are generated such that there is exactly one solution. You may not use the same element twice.
Your solution must use only constant extra space.

    class Solution {
    public:

    vector<int> twoSum(vector<int>& nums, int target) {
        int i = 0;
        int j = nums.size()-1;
        vector<int> ans;
        while(i<j){
            int sum = nums[i] + nums[j];
            if(sum==target){
                 return {i+1,j+1};
            }
            else if(sum>target){
                j--;
            }
            else{
                i++;
            }
        }
        return {};
    }};


# 15. 3Sum
#Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0. Notice that the solution set must not contain duplicate triplets.

# hashmap optimal 1

     class Solution {
       public:

    vector<vector<int>> threeSum(vector<int>& nums) {
        set<vector<int>> uniqueTriplets;
        for(int i = 0; i<nums.size();i++){
            int target = -nums[i];
            set<int> s;

            for(int j = i+1;j<nums.size();j++){
                int need = target - nums[j];
            
            if(s.find(need) != s.end()){
                vector<int> triplet ={nums[i],nums[j],need};
                sort(triplet.begin(),triplet.end());
                uniqueTriplets.insert(triplet);
            }

            s.insert(nums[j]);
            }
        }
     vector<vector<int>> ans(uniqueTriplets.begin(),uniqueTriplets.end());
     return ans;
     }

 # optimal 2
     class Solution {
    public:

    vector<vector<int>> threeSum(vector<int>& nums) {
        vector<vector<int>> ans;
        sort(nums.begin(),nums.end());
        for(int i = 0;i<nums.size();i++){
            if(i>0 && nums[i]==nums[i-1]) continue;

            int l = i+1;

            int r = nums.size()-1;
            while(l<r){
                int sum = nums[i] + nums[l] + nums[r];
                
                if(sum>0){
                    r--;
                }
                else if(sum<0){
                    l++;
                }
                else{
                   ans.push_back({nums[i],nums[l],nums[r]});
                   l++;
                   r--;
                   while(l<r && nums[l] ==nums[l-1] ) l++;
                }
                
            }
            
        }
        return ans;
    }};

# 11. Container With Most Water
#You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).
Find two lines that together with the x-axis form a container, such that the container contains the most water.
Return the maximum amount of water a container can store.
Notice that you may not slant the container.

    class Solution {
    public:

    int maxArea(vector<int>& height) {
        int ans = INT_MIN;
        int i = 0;
        int j = height.size()-1;
        while(i<j){
            int h = min(height[i],height[j]);
            int w = j-i;
            int vol = h*w;
            ans = max(vol,ans);
            if(height[i]<height[j]){
                i++;
            }
            else{
                j--;
            }
        }
        return ans;
    }
    };

# 121. Best Time to Buy and Sell Stock
  You are given an array prices where prices[i] is the price of a given stock on the ith day.
  You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.
  Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.


       class Solution {
       public:
    int maxProfit(vector<int>& prices) {
        int i = 0;
        int j = i+1;
        int maxprof = 0;
        while(j<prices.size()){
            if(prices[i]<prices[j]){
                int profit = prices[j]-prices[i];
                if(profit>maxprof){
                    maxprof = profit;
                }
            }
            else{
                i = j;
            
            }
            j++;
        }
        return maxprof;
    }
    };

