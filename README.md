# CodeLens AI

**AI-Assisted Multilingual Code Analysis and Comparison System Using Automata Theory**

CodeLens AI is an AI-assisted code analysis platform designed to analyze, validate, generate, and compare code across Mini Python, Mini C, and Mini C++.

## Live Demo

🚀 **Try CodeLens AI:** [Open Live Application](https://code-lens-ai-phi.vercel.app/)

## Application Preview

The following screenshot provides a preview of the CodeLens AI dashboard and its user interface.

<p align="center">
  <img src="./dashboard.png" alt="CodeLens AI Dashboard" width="100%">
</p>

<p align="center">
  <em>CodeLens AI – Application Dashboard</em>
</p>

## Overview

CodeLens AI combines compiler design concepts, automata theory, and AI-assisted code generation to provide an educational environment for multilingual code analysis and comparison.

## Key Features

- Lexical analysis and tokenization.
- Syntax analysis using supported grammar rules.
- Parse tree and AST generation where supported.
- AI-powered alternative code generation using Groq API.
- Independent validation of original and generated code.
- Comparison of token streams, syntax structures, and diagnostic messages.
- Execution output comparison where supported.

## Supported Languages

- Mini Python
- Mini C
- Mini C++

**Note:** These are educational language subsets, not complete implementations of the respective programming language standards. The Mini C++ interpreter uses a restricted AST-driven execution approach and is not a native C++ compiler.

## Technology Stack

| Component       | Technology                  |
| --------------- | --------------------------- |
| Frontend        | React, TypeScript, Vite     |
| Backend         | Python, FastAPI, Pydantic   |
| AI Integration  | Groq API                    |
| Code Analysis   | Lexical and Syntax Analysis |
| Version Control | Git and GitHub              |

## System Architecture

React frontend communicates with the FastAPI backend, which coordinates the language analyzers, AI code generation, and supported execution and comparison processes.

## Project Modules

### Module 1 – Automata-Based Multilingual Lexical and Syntax Analysis

Analyzes source code using lexical analysis and grammar-based syntax validation, generating tokens and syntax structures where supported.

### Module 2 – AI-Assisted Code Generation, Validation and Comparison

Uses Groq AI to generate alternative code and independently analyzes both versions to compare their structures, diagnostics, and supported execution outputs.

## Installation and Setup

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd CodeLens-AI
```

Install backend dependencies:

```bash
cd backend
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn main:app --reload
```

Install frontend dependencies in another terminal:

```bash
cd frontend
npm install
npm run dev
```

Configure the required Groq API credentials using the environment variables specified by the project.

*Adjust directory names and startup commands if your repository uses a different structure.*

## Project Objectives

- Apply automata theory concepts to lexical analysis.
- Implement grammar-based syntax validation.
- Explore AI-assisted code generation.
- Compare original and AI-generated code.
- Provide an educational platform for understanding compiler design concepts.

## Sustainable Development Goals

- **SDG 4 – Quality Education:** Supports practical learning of programming and compiler design.
- **SDG 9 – Industry, Innovation and Infrastructure:** Explores AI-assisted software development and code analysis.

## Future Enhancements

- Expand supported language constructs.
- Improve semantic and diagnostic analysis.
- Add more comprehensive code comparison.
- Introduce additional test cases and execution environments.
- Improve visualization of parse trees and AST structures.

## Limitations

- The analyzers support defined educational language subsets.
- AI-generated code may contain errors and requires independent validation.
- Successful lexical or syntax analysis does not guarantee runtime correctness or semantic equivalence.
- Execution support differs between language implementations.

## Team

| Member      | Role                        |
| ----------- | --------------------------- |
| Deepak R    | Development and Integration |
| Jayaprakash | Development and Testing     |

## Institution

**SIMATS Engineering**
Saveetha Institute of Medical and Technical Sciences, Chennai, India.

---

*CodeLens AI – Making Code Analysis and Comparison More Understandable Through Automata Theory and Artificial Intelligence.*
