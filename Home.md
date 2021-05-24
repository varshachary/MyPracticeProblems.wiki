Welcome to the MyPracticeProblems wiki!

Important Learnings:
(A)When I was solving the "Sum of all odd length subarrays" problem from leetcode I got some very new important learnings:
1) In order to find the number of times a integer is repeated in different sub arrays we can use the principle-> number of Starts with and ends with node. ie) We can find how many times an array element has been in the starting and ending position in different sub arrays which is generally-(ind +1)*(len(main_arr)-ind)
2)In order to find the median for an odd number we could use the following formula:(n+1)//2
(B)Finding Highest altitude problem:
Form an array to find the distance gained from each altitude value and easily return the max to find the highest altitude. :) or simply hold current_alt and max_alt variables alone instead of creating an altitude array
(C)In morse code problem--Learnt about ord() function which basically returns the ASCII value of a character.
Additionally, if there is an array of mapping for characters-a-Z, we could simply get the corresponding mapping for any character by obtaining the mapping[ord(letter_to_be_mapped)-ord('a')] assuming the mapping is present only for lowercase characters.

(D)While solving number of good pairs problem,learnt that If you know the counts of each element in the list, then the number of Identical pairs that can be generated for each element with a count of n is given as n*(n-1)/2, and Counter() function is used to find the count of each element-return type dictionary.
