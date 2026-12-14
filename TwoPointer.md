#125. Valid Palindrome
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
        


    }
};
