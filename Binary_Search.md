# 74. Search a 2D Matrix
You are given an m x n integer matrix matrix with the following two properties:Each row is sorted in non-decreasing order.The first integer of each row is greater than the last integer of the previous row.Given an integer target, return true if target is in matrix or false otherwise.You must write a solution in O(log(m * n)) time complexity.

    class Solution {
     public:
      bool searchMatrix(vector<vector<int>>& matrix, int target) {
      int row = matrix.size();
      int cols = matrix[0].size();  
      int low  = 0;
      int high = row*cols -1;

      while(low<=high){
        int mid = low + (high - low)/2;
        int i = mid/cols;
        int j = mid%cols;
        if(matrix[i][j]==target) return true;
        else if(matrix[i][j]>target) high = mid-1;
        else low = mid +1;

      }
         return false;
    }
    };

# 875. Koko Eating Bananas 
  Koko loves to eat bananas. There are n piles of bananas, the ith pile has piles[i] bananas. The guards have gone and will come back in h hours.Koko can decide her bananas-per-hour eating speed of k. Each hour, she chooses some pile of bananas and eats k bananas from that pile. If the pile has less than k bananas, she eats all of them instead and will not eat any more bananas during this hour.Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.Return the minimum integer k such that she can eat all the bananas within h hours.

         class Solution {
    public:
    int minEatingSpeed(vector<int>& piles, int h) {
        int n = piles.size();
        int high  = INT_MIN;
        int low = 1;
        for(int i  = 0;i<n;i++){
            high = max(high,piles[i]);
        }
        int ans = high;
        while(low<=high){
            int mid = low + (high -low)/2;
            long long  hours = 0;
            for(int i = 0;i<n;i++){
                int ghante = ceil((double)piles[i]/mid);
                hours = hours + ghante;
            }
            if(hours <= h){
                ans = mid;
                high = mid - 1;
            }
            else {
                low = mid +1;
            }
        }
        return ans;
     }
     };
