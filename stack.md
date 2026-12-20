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


# 739. Daily Temperatures
   Given an array of integers temperatures represents the daily temperatures, return an array answer such that answer[i] is the number of days you have to wait after the ith day to get a warmer temperature. If there is no future day for which this is possible, keep     answer[i] == 0 instead.

    class Solution {
     public:
     vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n = temperatures.size();
        vector<int> ans(n,0);
        stack<int> st;
        for(int i = 0;i<n;i++){
            while(!st.empty() && temperatures[i]>temperatures[st.top()]){
                  ans[st.top()] = i-st.top();
                  st.pop();
            }
            st.push(i);
        }
        
        return ans;
    }
    };
# Hard
# 84. Largest Rectangle in Histogram 
Given an array of integers heights representing the histogram's bar height where the width of each bar is 1, return the area of the largest rectangle in the histogram.

     class Solution {
    public:
    
    int largestRectangleArea(vector<int>& heights) {
        int n = heights.size();
        int ans = 0;
        vector<int> rightsmall(n,n);
        vector<int> leftsmall(n,-1);
        stack<int> st;
        for(int i= n-1;i>=0;i--){
           while(st.size()>0 && heights[st.top()]>=heights[i]){
            st.pop();
           }
           if(!st.empty()) rightsmall[i] = st.top();
           st.push(i);
        }
        stack<int> s;
        for(int i = 0;i<n;i++ ){
            while(s.size()>0 && heights[st.top()]>heights[i]){
                  s.pop();
            }
            if(!s.empty()) leftsmall[i] = s.top();
            s.push(i);
        }
        



        for(int i = 0;i<heights.size();i++){
            int r = rightsmall[i];
            int l = leftsmall[i];
            int width = r - l -1;
            int currArea = heights[i]*width;
            ans = max(currArea,ans);
        }
        return ans;
    }
};
    
   



