🔍 Find Missing and Repeated Values

A C++ solution to find the repeated and missing numbers in an (n \times n) matrix using an unordered set and mathematical calculations.

📌 Problem Statement

Given an (n \times n) matrix containing numbers from 1 to (n^2), every number appears exactly once except:

- One number appears twice.
- One number is missing.

The task is to find both numbers.

💡 Approach

This solution uses an "unordered_set" to identify duplicate elements and mathematical calculations to determine the missing number.

Algorithm

1. Traverse the matrix using nested loops.
2. Store each number in an unordered set.
3. If a number already exists in the set, identify it as the repeated number.
4. Calculate the expected sum of numbers from 1 to (n^2).
5. Subtract the actual sum and adjust for the repeated number to find the missing number.
6. Return the repeated and missing numbers.

💻 Example

Input:

grid = [[9,1,7],[8,9,2],[3,4,6]]

Output:

[9,5]

Explanation:

- Repeated number = 9
- Missing number = 5

🛠️ Technologies Used

- C++
- STL (unordered_set)
- Arrays and Matrices

⏱️ Complexity Analysis

- Time Complexity: O(n²) average time, where n is the matrix dimension.
- Space Complexity: O(n²) for storing elements in the unordered set.

📂 Project Structure

find-missing-and-repeated-values/
│
├── docs/
│   └── problem.md
│
├── src/
│   └── find_missing_repeated.cpp
│
└── README.md

👩‍💻 Author

Ritu Sangwan

GitHub: https://github.com/Ritu-Sangwan


