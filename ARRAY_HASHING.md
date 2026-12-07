 # 238 Product of Array Except Self
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].
The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.
You must write an algorithm that runs in O(n) time and without using the division operation.

class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        vector<int> ans(nums.size(),1);
      //vector<int> pre(nums.size(),1);

        for(int i = 1;i<nums.size();i++){
            ans[i] = ans[i-1]*nums[i-1];
        }
        int suffix = 1;
        for(int i = nums.size()-2; i>=0 ;i--){
           suffix *= nums[i+1];
           ans[i] *=suffix;
        }
        return ans;
    }
};




# 36. Valid Sudoku

Determine if a 9 x 9 Sudoku board is valid. Only the filled cells need to be validated according to the following rules:
Each row must contain the digits 1-9 without repetition.
Each column must contain the digits 1-9 without repetition.
Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without repetition.
Note:
A Sudoku board (partially filled) could be valid but is not necessarily solvable.
Only the filled cells need to be validated according to the mentioned rules.




class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {

        // Step 1: Create 9 HashSets each for rows, columns and 3x3 boxes
        unordered_set<char> rows[9];
        unordered_set<char> cols[9];
        unordered_set<char> boxes[9];

        // Step 2: Traverse the entire 9x9 Sudoku board
        for(int i = 0; i < 9; i++){
            for(int j = 0; j < 9; j++){

                // Step 3: Get the current cell value
                char ch = board[i][j];

                // Step 4: Skip empty cells
                if(ch == '.')
                    continue;

                // Step 5: Calculate the corresponding 3x3 box index
                int box = (i / 3) * 3 + (j / 3);

                // Step 6: Check for duplicates in row, column or box
                if(rows[i].count(ch) ||
                   cols[j].count(ch) ||
                   boxes[box].count(ch)){
                    return false;
                }

                // Step 7: Store the current digit in respective HashSets
                rows[i].insert(ch);
                cols[j].insert(ch);
                boxes[box].insert(ch);
            }
        }

        // Step 8: No duplicates found, so Sudoku is valid
        return true;
    }
};
