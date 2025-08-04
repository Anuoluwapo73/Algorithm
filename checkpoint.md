# 📘 Algorithm: Sentence Analysis

### 🧾 Goal:
To calculate:
- The total number of characters (length)
- The number of words (words are space-separated)
- The number of vowels in the sentence

### 📋 Steps:
1. Start
2. Initialize:
   - `length` ← 0
   - `words` ← 1
   - `vowels` ← 0
3. Read the sentence (ending with a period `.`)
4. For each character:
   - Add 1 to `length`
   - If character is space: increment `words`
   - If character is vowel: increment `vowels`
   - If character is period `.`, stop reading
5. Output the results
6. End
