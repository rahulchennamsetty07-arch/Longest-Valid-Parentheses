# Longest Valid Parentheses

## Problem
Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Examples

Example 1:
Input: "(()"
Output: 2

Example 2:
Input: ")()())"
Output: 4

Example 3:
Input: ""
Output: 0

## Approach
I used a stack-based approach to solve this problem efficiently.

1. Initialize a stack with -1 as the base index.
2. Push the index whenever an opening parenthesis '(' is found.
3. When a closing parenthesis ')' is found, pop the stack.
4. If the stack becomes empty, push the current index as the new base.
5. Otherwise, calculate the valid substring length and update the maximum length.

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Language
C++17
