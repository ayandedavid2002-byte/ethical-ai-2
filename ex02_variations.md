``` Python

import string  # to handle punctuation

def is_palindrome(s):
    """
    Check if a string is a palindrome.
    Ignores spaces, punctuation, and capitalization.
    """
    # Normalize string: lowercase, remove spaces and punctuation
    s = s.lower()
    s = ''.join(char for char in s if char in string.ascii_lowercase + string.digits)
   
    # Initialize pointers
    left = 0
    right = len(s) - 1
   
    # Compare characters from both ends
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
   
    return True






-   Reflect on what AI added that you didn't consider initially.

-   