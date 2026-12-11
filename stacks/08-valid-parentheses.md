8. Valid Parentheses

Platform: LeetCode

Problem Number: 20

Difficulty: Easy

Topic: Stack

Language: C

Problem Description08

Given a string containing parentheses, determine whether all opening and closing brackets are correctly matched and arranged in the correct order.

Approach

Use a stack to store opening brackets. For every closing bracket, check whether it matches the most recently inserted opening bracket. If all brackets match and the stack is empty at the end, return true; otherwise, return false.

Complexity Analysis

Time Complexity: O(n)

Space Complexity: O(n)

Learning Outcome

Learned stack operations such as push and pop, LIFO (Last In, First Out) and bracket matching.