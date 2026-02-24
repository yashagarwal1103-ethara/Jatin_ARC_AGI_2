# ARC AGI Challenge - Game 2

This project contains an ARC (Abstraction and Reasoning Corpus) puzzle challenge dataset and associated code for exploring and solving pattern recognition tasks.

## Project Description

The Abstraction and Reasoning Corpus (ARC) is a benchmark for measuring progress towards Artificial General Intelligence (AGI). It consists of visual reasoning tasks that require identifying patterns, transformations, and abstractions from examples.

This repository focuses on **Game 2**, a specific ARC challenge puzzle with training examples and test cases.

## Files

- **game2.json** - Contains the training and test data for the ARC puzzle, with input/output grid pairs representing the pattern to be learned and replicated.

## Data Format

The `game2.json` file is structured as follows:

```json
{
  "train": [
    {
      "input": [[grid_data]],
      "output": [[grid_data]]
    },
    ...
  ],
  "test": [
    {
      "input": [[grid_data]],
      "output": [[grid_data]]
    },
    ...
  ]
}
```

Where each grid is a 2D array of integers representing colors or patterns.

## Objective

The goal is to:
1. Analyze the training examples to identify the transformation rule
2. Understand the pattern or abstraction being tested
3. Apply the learned pattern to solve the test cases

## Getting Started

To work with this dataset:

1. Load the JSON file to access training and test examples
2. Analyze the input-output pairs to identify the transformation rule
3. Implement a solution that correctly transforms test inputs to expected outputs

## References

- [ARC Benchmark](https://github.com/fchollet/ARC) - Official repository
- [ARC Prize](https://www.arcprize.org/) - Challenge competition and leaderboard

## Author

Jatin

---

*Last Updated: February 2026*
