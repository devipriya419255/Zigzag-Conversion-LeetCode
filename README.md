# 📉 LeetCode 6: ZigZag Conversion (C++)

An intuitive simulation approach to rearrange a string into a zigzag pattern based on a specified number of rows.

## 📖 Problem Description
The string `"PAYPALISHIRING"` is written in a zigzag pattern on a given number of rows like this:
And then read line by line: `"PAHNAPLSIIGYIR"`. Write the code that takes a string and makes this conversion given a number of rows.

### Example
- **Input:** `s = "PAYPALISHIRING", numRows = 3`
- **Output:** `"PAHNAPLSIIGYIR"`

## 🛠️ Technical Approach
This solution uses a **Directional Simulation** strategy:
1. **Row Tracking:** We create an array (or vector) of strings, where each string represents one row of the zigzag.
2. **Direction Toggle:** We use a boolean flag `goingDown` to track the vertical movement. 
3. **Traversal:** 
   - We iterate through the string character by character.
   - We "bounce" back up when we hit the bottom row and "bounce" back down when we hit the top row.
4. **Result Assembly:** Finally, we concatenate all row strings to form the final result.

## 📊 Complexity Analysis
- **Time Complexity:** $O(n)$ — We iterate through the input string exactly once.
- **Space Complexity:** $O(n)$ — We store the characters in a vector of strings that ultimately equals the length of the input string.

## 💡 Key Edge Cases Handled
- `numRows = 1`: The string remains unchanged.
- `s.length() <= numRows`: No zigzagging is possible; return the original string.
- Very short strings or large `numRows`.
