# 📄 Document Similarity Checker Using LCS

A **Document Similarity Checker** developed using the C programming language and the **Longest Common Subsequence (LCS)** algorithm. This project uses Dynamic Programming to compare two text documents, identify their longest common subsequence, and calculate a similarity percentage.

The system also displays the Dynamic Programming (DP) table to illustrate how the LCS algorithm works step by step.

## 🚀 Features

- **File Reading:** Reads text from two input files (`doc1.txt` and `doc2.txt`).
- **Text Preprocessing:** Ignores spaces and newline characters during comparison.
- **LCS Calculation:** Finds the Longest Common Subsequence between two documents.
- **LCS Reconstruction:** Reconstructs and displays the actual common subsequence using backtracking.
- **DP Table Visualization:** Displays the Dynamic Programming table used during computation.
- **Similarity Percentage:** Calculates the similarity score between two documents.

## 🛠️ Technologies Used

- **Programming Language:** C
- **Algorithm:** Longest Common Subsequence (LCS)
- **Technique:** Dynamic Programming
- **Data Structures:** Arrays and 2D Matrix
- **Compiler:** GCC
- **IDE:** Code::Blocks

## 🧠 Algorithm Used

### Longest Common Subsequence (LCS)

The LCS algorithm identifies the longest sequence of characters that appears in both documents while maintaining their original order. The characters do not need to be consecutive.

Dynamic Programming is used to store intermediate results in a 2D table, avoiding repeated calculations.

### Similarity Calculation

The similarity percentage is calculated using the following formula:

\[
Similarity = \frac{2 \times LCS\ Length}{Length\ of\ Doc1 + Length\ of\ Doc2} \times 100
\]

This formula provides a normalized similarity score between 0% and 100%.

## ⚙️ How It Works

1. Reads two text files from the project directory.
2. Removes spaces and newline characters during preprocessing.
3. Calculates the LCS using a Dynamic Programming table.
4. Uses backtracking to reconstruct the longest common subsequence.
5. Displays the LCS length and the actual LCS string.
6. Prints the complete DP table for visualization.
7. Calculates and displays the final similarity percentage.

## ⏱️ Time and Space Complexity

| Operation | Complexity |
|---|---|
| Building LCS Table | O(n × m) |
| LCS Reconstruction | O(n + m) |
| Overall Time Complexity | O(n × m) |
| Space Complexity | O(n × m) |

Here, `n` and `m` represent the lengths of the two documents.

## 💻 Installation and Execution

### Prerequisites

- GCC Compiler
- Code::Blocks or any C-compatible IDE
- Linux, Windows, or another compatible environment

### Project Structure

```text
Document-Similarity-Checker/
│
├── Document Similarity Checker.c
├── doc1.txt
├── doc2.txt
└── README.md
```

### Compile the Program

```bash
gcc "Document Similarity Checker.c" -o similarity_checker
```

### Run the Program

```bash
./similarity_checker
```

**Note:** Keep `doc1.txt` and `doc2.txt` in the same working directory from which you run the executable.

## 📊 Sample Output

The program displays:

- Content of Document 1
- Content of Document 2
- Length of the LCS
- Actual Longest Common Subsequence
- Dynamic Programming Table
- Final Similarity Percentage

### Example Results

| Test Case | Document 1 | Document 2 | LCS Length | Similarity |
|---|---|---|---|---|
| 1 | HELLO | YELLOW | 4 | 72.73% |
| 2 | ABCDEFG | HABCEDFG | 7 | 93.33% |

## ⚠️ Challenges and Limitations

- Only exact character matching is supported.
- Paraphrased text and synonyms are not detected.
- The algorithm measures structural similarity, not semantic similarity.
- Time and memory requirements increase for larger documents because of the DP table.

## 🎯 Learning Outcomes

Through this project, we gained practical experience in:

- Understanding Dynamic Programming.
- Implementing the Longest Common Subsequence algorithm.
- Working with arrays and 2D matrices.
- Applying backtracking to reconstruct solutions.
- Analyzing time and space complexity.
- Using algorithmic techniques to solve real-world text comparison problems.

---

*This project demonstrates the practical application of Dynamic Programming and the LCS algorithm for document comparison and similarity analysis.*
