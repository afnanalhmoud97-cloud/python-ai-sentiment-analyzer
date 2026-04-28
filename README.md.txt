# AI Sentiment Analyzer

## Project Description
This is a Python CLI-based program developed to analyze user text and predict its sentiment. [cite_start]The tool detects whether a sentence is **Positive**, **Negative**, or **Neutral** by matching keywords from predefined lists [cite: 5-8].

## Features
* [cite_start]**Real-time Analysis**: Processes input and provides instant feedback[cite: 15].
* [cite_start]**Case Insensitivity**: Automatically converts all input to lowercase for accurate matching[cite: 12].
* [cite_start]**Input Validation**: Handles empty or invalid inputs properly[cite: 17, 44].
* [cite_start]**Keyword Counting**: Counts the specific number of positive and negative words found in each sentence [cite: 14, 48-51].

## How It Works
1. [cite_start]The program prompts the user to enter a sentence[cite: 11, 41].
2. [cite_start]It compares the words in the sentence against a list of positive and negative keywords [cite: 24, 48-51].
3. [cite_start]It outputs the final AI Result based on which count is higher [cite: 54-59].
4. [cite_start]The program continues to run until the user types `exit`[cite: 16, 42].

## Requirements
* Python 3.x

## How to Run
1. Navigate to the project folder.
2. Run the script using the following command:
```bash
python analyzer.py