# 📄 Document Similarity Checker Using LCS

I built this project as part of my **Algorithms (CSE246)** course. It is a C-based application that compares two text documents using the **Longest Common Subsequence (LCS)** algorithm to measure their similarity.

The project applies **Dynamic Programming** to identify the longest common sequence of characters between two documents, reconstruct the actual subsequence, and calculate a similarity percentage.

## 🚀 Features

- **Document Reading:** Reads text from two separate input files.
- **Text Preprocessing:** Ignores spaces and newline characters during comparison.
- **LCS Calculation:** Finds the Longest Common Subsequence between two documents.
- **LCS Reconstruction:** Displays the actual common subsequence.
- **Dynamic Programming Table:** Generates and displays the DP table used in the calculation.
- **Similarity Percentage:** Calculates the similarity score between two documents.
- **File Handling:** Reads document content directly from text files.

## 🛠️ Technologies Used

- **Programming Language:** C
- **Algorithm:** Longest Common Subsequence (LCS)
- **Technique:** Dynamic Programming
- **Data Structures:** Arrays and 2D Matrix
- **Compiler:** GCC
- **IDE:** Code::Blocks

## 🧠 Algorithm Used

### Longest Common Subsequence (LCS)

The LCS algorithm identifies the longest sequence of characters that appears in both documents while maintaining their original order.

This project uses Dynamic Programming to solve the LCS problem efficiently by storing intermediate results in a 2D table instead of repeatedly solving the same subproblems.

### Similarity Calculation

The similarity percentage is calculated using the following formula:

\[
Similarity = \frac{2 \times LCS\ Length}{Length\ of\ Doc1 + Length\ of\ Doc2} \times 100
\]

## ⚙️ How It Works

1. Reads two input text files (`doc1.txt` and `doc2.txt`).
2. Removes spaces and newline characters from the document contents.
3. Builds a 2D Dynamic Programming table to calculate the LCS.
4. Reconstructs the actual Longest Common Subsequence using backtracking.
5. Displays the LCS length and the reconstructed subsequence.
6. Prints the Dynamic Programming table.
7. Calculates and displays the final similarity percentage.

## 💻 Installation and Execution

### Prerequisites

- GCC Compiler
- Code::Blocks or another C-compatible development environment

### Compile the Program

```bash
gcc "Document Similarity Checker.c" -o similarity_checker
```

### Run the Program

```bash
./similarity_checker
```

**Note:** Keep `doc1.txt` and `doc2.txt` in the same directory as the executable when running the program.

## 📊 Sample Output

**Test Case 1**

```text
Document 1: HELLO
Document 2: YELLOW

Length of LCS: 4

LCS: ELLO

Similarity: 72.73%
```

**Test Case 2**

```text
Document 1: ABCDEFG
Document 2: HABCDFG

Length of LCS: 6

LCS: ABCDFG

Similarity: 85.71%
```

## ⏱️ Time and Space Complexity

| Operation | Complexity |
|---|---|
| Building LCS Table | O(n × m) |
| LCS Reconstruction | O(n + m) |
| Overall Time Complexity | O(n × m) |
| Space Complexity | O(n × m) |

Here, `n` and `m` represent the lengths of the two documents.

## ⚠️ Limitations

- Compares exact character sequences rather than semantic meaning.
- Cannot identify paraphrased text or synonyms.
- Large documents require significant memory because of the 2D Dynamic Programming table.
- Measures structural text similarity, not contextual similarity.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding and implementing Dynamic Programming.
- Solving sequence comparison problems using LCS.
- Working with 2D arrays and matrices.
- Implementing backtracking to reconstruct solutions.
- Analyzing time and space complexity.
- Applying theoretical algorithm concepts to a practical problem.

---

*Built with C using the Longest Common Subsequence algorithm and Dynamic Programming.*
