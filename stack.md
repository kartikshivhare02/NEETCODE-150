# 20. Valid Parentheses
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

       class Solution {
     public:
    bool isValid(string s) {
        stack<char> st;
        if(s.length()<=1) return false;
        if(s[0]==')' || s[0]=='}' || s[0]==']') return false;
        for(int i = 0 ;i<s.length();i++){
            if(s[i]==')'){
                if(!st.empty() && st.top()=='(') st.pop();
                else return false;
            }
            else if(s[i]=='}'){
                if(!st.empty() && st.top()=='{') st.pop();
                else return false;
            }
            else if(s[i]==']'){
                if(!st.empty() && st.top()=='[') st.pop();
                else return false;
            }
            else st.push(s[i]);
        }
      if(st.size()==0) return true;
      else return false;
    }
    };
