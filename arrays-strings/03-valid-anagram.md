3. Valid Anagram

Platform: LeetCode

Problem Number: 242

Difficulty: Easy

Topic: Strings

Language: C

Problem Description

Given two strings, determine whether one string is an anagram of the other.

Approach

Use a frequency-counting array of size 26 to count lowercase English letters. Increase the count for characters in the first string and decrease it for characters in the second string. If all counts are zero, the strings are anagrams.

Complexity Analysis

Time Complexity: O(n)

Space Complexity: O(1)

Learning Outcome

Learned character frequency counting and array-based string comparison.