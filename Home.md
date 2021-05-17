Welcome to the MyPracticeProblems wiki!

Important Learnings:
(I)When I was solving the "Sum of all odd length subarrays" problem from leetcode I got some very new important learnings:
1) In order to find the number of times a integer is repeated in different sub arrays we can use the principle-> number of Starts with and ends with node. ie) We can find how many times an array element has been in the starting and ending position in different sub arrays which is generally-(ind +1)*(len(main_arr)-ind)
2)In order to find the median for an odd number we could use the following formula:(n+1)//2
(II)Finding Highest altitude problem:
Form an array to find the distance gained from each altitude value and easily return the max to find the highest altitude. :) or simply hold current_alt and max_alt variables alone instead of creating an altitude array
(III)In morse code problem--Learnt about ord() function which basically returns the ASCII value of a character.
Additionally, if there is an array of mapping for characters-a-Z, we could simply get the corresponding mapping for any character by obtaining the mapping[ord(letter_to_be_mapped)-ord('a')] assuming the mapping is present only for lowercase characters.
