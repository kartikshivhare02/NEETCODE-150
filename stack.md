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


# 155. Min Stack
  Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.
  Implement the MinStack class:
  MinStack() initializes the stack object.
  void push(int value) pushes the element value onto the stack.
  void pop() removes the element on the top of the stack.
  int top() gets the top element of the stack.
  int getMin() retrieves the minimum element in the stack.
  You must implement a solution with O(1) time complexity for each function.

space complexity o(2n) 

              class MinStack {
         public:
         stack<pair<int,int>>  st;
    MinStack() {
        
    }
    
    void push(int value) {
        if(st.empty()){
            st.push({value,value});
        }
        else{
            int minv = min(value,st.top().second);
            st.push({value,minv});
        }
    }
    
    void pop() {
        st.pop();
    }
    
    int top() {
        return st.top().first;
    }
    
    int getMin() {
        return st.top().second;
    }
    };



