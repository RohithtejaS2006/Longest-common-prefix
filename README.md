# Longest-common-prefix
class Solution:     def longestCommonPrefix(self,s):         if not s:return ""         p=s[0]         for w in s[1:]:             while not w.startswith(p):                 p=p[:-1]                 if not p:return ""         return p
