# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a collection of logical riddles in Markdown format. The repository contains purely text-based content with no code, build processes, or tests. All riddles are self-contained logic puzzles requiring no external knowledge or tricks.

## Directory Structure

- `README.md` - Main documentation with riddle list and contribution guidelines
- `riddles/` - Contains all riddle files (34 riddles currently)
- `solutions/` - Contains solution files for each riddle
- `canonical-solutions/` - Contains canonical solutions for 10 original riddles

## File Naming Convention

- Riddles: Single-word filename in `riddles/` directory (e.g., `bridge.md`)
- Solutions: Same name with `_solution` suffix in `solutions/` directory (e.g., `bridge_solution.md`)
- All riddle files must link to their solution at the bottom
- All solution files must link back to their riddle

## Markdown Formatting Rules

1. Maximum 80 characters per line
2. Use consistent header levels (title with `=`, sections with `#`)
3. Solution links format: `[**Solution**](../solutions/WORD_solution.md)`
4. Back links format: `[**Back to riddle**](../riddles/WORD.md)`

## Riddle Categories

The collection includes various types of logical puzzles:
- Mathematical optimization (eggs, horse, secretary)
- Logic and deduction (eyes, muddy, prisoners)
- Game theory (pirates, chess, generals)
- Computer science concepts (philosophers, marriage, tournament)
- Physics/mechanics (ants, bridge, fuses)
- Combinatorial problems (coins, boxes, poison)

## Quality Standards

When adding or modifying riddles:
- Ensure pure logical solutions without tricks
- Provide clear, unambiguous problem statements
- Include all necessary constraints and rules
- Solutions should explain both the answer and the reasoning
- Mathematical proofs should be rigorous when applicable