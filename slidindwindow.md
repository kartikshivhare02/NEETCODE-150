# 1052. Grumpy Bookstore Owner
  There is a bookstore owner that has a store open for n minutes. You are given an integer array customers of length n where customers[i] is the number of the customers that enter the store at the start of the ith minute and all those customers leave after the end of that minute.
 During certain minutes, the bookstore owner is grumpy. You are given a binary array grumpy where grumpy[i] is 1 if the bookstore owner is grumpy during the ith minute, and is 0 otherwise.
 When the bookstore owner is grumpy, the customers entering during that minute are not satisfied. Otherwise, they are satisfied.
 The bookstore owner knows a secret technique to remain not grumpy for minutes consecutive minutes, but this technique can only be used once.
 Return the maximum number of customers that can be satisfied throughout the day.

      class Solution {
     public:
     int maxSatisfied(vector<int>& customers, 
                     vector<int>& grumpy, int minutes) {

        int sum = 0;
        int ans = 0;
        int k = minutes;

        // First window
        for(int p = 0; p < k; p++){
            if(grumpy[p] == 1){
                sum += customers[p];
            }
        }

        int maxsum = sum;
        int i = 1;
        int j = k;
        int maxidx = j - 1;

        // Sliding window
        while(j < customers.size()){

            if(grumpy[j] == 1){
                sum += customers[j];
            }

            if(grumpy[i-1] == 1){
                sum -= customers[i-1];
            }

            if(sum > maxsum){
                maxsum = sum;
                maxidx = j;
            }

            i++;
            j++;
        }

        // Make the owner non-grumpy in the best window
        for(int i = maxidx; i >= maxidx-k+1; i--){
            grumpy[i] = 0;
        }

        // Finding answer
        for(int i = 0; i < customers.size(); i++){
            if(grumpy[i] == 0){
                ans += customers[i];
            }
        }

        return ans;
    }
};
