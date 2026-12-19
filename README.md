# CodeLens AI
### AI-Assisted Multilingual Code Analysis and Comparison System Using Automata Theory

CodeLens AI is an interactive, AI-assisted web application designed to analyse, validate, and compare source code written in **Mini Python, Mini C, and Mini C++**.

The platform combines concepts from **Automata Theory, Compiler Design, and Artificial Intelligence** to help users understand how programming languages process source code.

It performs lexical analysis, syntax analysis, token generation, parse tree and Abstract Syntax Tree (AST) generation. It also integrates Groq AI to generate alternative code implementations and provides independent validation and comparison of original and AI-generated code.

---

## 🚀 Key Features

- **Multilingual Code Analysis:** Supports Mini Python, Mini C, and Mini C++.
- **Lexical Analysis:** Identifies keywords, identifiers, operators, constants, and symbols.
- **Token Generation:** Converts source code into classified tokens.
- **Syntax Analysis:** Validates source code against the supported grammar.
- **Parse Tree Generation:** Represents the grammatical structure of source code.
- **Abstract Syntax Tree (AST):** Provides a simplified representation of program structure.
- **AI Code Generation:** Uses Groq AI to generate alternative code implementations.
- **Independent Code Validation:** Analyses original and AI-generated code separately.
- **Code Comparison:** Compares token streams, syntax structures, and diagnostic information.
- **Execution Output Comparison:** Available for supported execution paths.
- **Interactive Interface:** Provides a unified environment for code analysis and comparison.

---

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
                 USER
                   |
                   v
       React + TypeScript + Vite
             (Frontend)
                   |
                   v
             FastAPI Backend
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Mini      Mini     Mini
      Python       C       C++
      Analyzer  Analyzer  Analyzer
          |        |        |
          +--------+--------+
                   |
                   v
          Analysis Results
       Tokens | Parse Tree | AST
                   |
                   v
              Groq AI
        Alternative Generation
                   |
                   v
        Independent Validation
                   |
                   v
          Code Comparison
                   |
                   v
            Final Results
```

---

## 🧠 Modules

### Module 1: Automata-Based Multilingual Lexical and Syntax Analysis

This module analyses source code using compiler front-end concepts.

**Workflow:**

1. Accept source code from the user.
2. Perform lexical analysis.
3. Identify and classify tokens.
4. Perform syntax analysis using supported grammar rules.
5. Generate parse trees.
6. Generate Abstract Syntax Trees.
7. Display analysis results and diagnostics.

**Concepts Used:**
- Finite Automata
- Regular Expressions
- Context-Free Grammars
- Lexical Analysis
- Syntax Analysis
- Parsing

### Module 2: AI-Assisted Code Generation, Validation and Comparison

This module integrates artificial intelligence into the code analysis workflow.

**Workflow:**

1. Accept the original source code.
2. Send a generation request to Groq AI.
3. Generate an alternative implementation.
4. Display the generated code separately.
5. Independently validate both versions.
6. Compare available tokens, syntax structures, and diagnostics.
7. Present the comparison results.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Frontend Language | TypeScript |
| Frontend Build Tool | Vite |
| Backend | Python |
| Backend Framework | FastAPI |
| Data Validation | Pydantic |
| AI Integration | Groq API |
| Analysis | Custom Lexers and Parsers |

---

## 📂 Supported Languages

| Language | Analysis | Execution |
|---|---|---|
| Mini Python | Lexical and Syntax Analysis | Supported execution path |
| Mini C | Lexical and Syntax Analysis | Supported execution path |
| Mini C++ | Lexical and Syntax Analysis | Restricted AST-based educational interpreter |

**Note:** CodeLens AI supports educational subsets of these languages, not their complete language specifications. The Mini C++ interpreter is not a native C++ compiler.

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git
- Groq API key for AI-assisted generation

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd CodeLens-AI
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

Install the project dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables according to the project's `.env.example` file, including the Groq API key.

Start the backend using the project's FastAPI entry point. For example, if the application entry point is `main.py`:

```bash
uvicorn main:app --reload
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Open the local URL displayed by Vite in your browser.

**Note:** Update the directory names and backend entry-point command if your repository uses a different structure.

---

## 🔍 How It Works

1. Select a supported programming language.
2. Enter your source code in the editor.
3. Run the code analysis.
4. View tokens, syntax diagnostics, parse tree, and AST where supported.
5. Request an alternative implementation using AI.
6. Validate the original and generated code independently.
7. Compare their analysis results.

---

## 🎯 Project Objectives

- Apply Automata Theory concepts to practical code analysis.
- Demonstrate lexical and syntax analysis.
- Visualise program structure using parse trees and ASTs.
- Integrate AI-assisted code generation.
- Independently validate and compare alternative implementations.
- Provide an interactive learning platform for Compiler Design concepts.

---

## 🌍 Sustainable Development Goals

**SDG 4 – Quality Education**

Supports interactive and practical learning of programming, Automata Theory, and Compiler Design.

**SDG 9 – Industry, Innovation and Infrastructure**

Promotes technological innovation through AI-assisted multilingual code analysis.

---

## 🔮 Future Enhancements

- Support for additional programming languages.
- Improved interactive automata visualisation.
- Expanded grammar and semantic analysis.
- Advanced code-quality and complexity analysis.
- Automated test-case generation.
- Enhanced AI-assisted debugging and explanation.
- Improved deployment and scalability.

---

## ⚠️ Limitations

- Analysis is limited to the implemented language subsets.
- AI-generated code is not guaranteed to be correct.
- Syntax validation does not prove semantic equivalence.
- Execution capabilities differ between supported languages.
- Mini C++ uses a restricted educational interpreter rather than a complete native compiler.

---

## 👨‍💻 Project Team

**Project:** CodeLens AI

**Title:** AI-Assisted Multilingual Code Analysis and Comparison System Using Automata Theory

**Department:** Computer Science and Engineering

**Institution:** SIMATS Engineering, Saveetha Institute of Medical and Technical Sciences

| Team Member | Register Number |
|---|---|
| Deepak R | 192511008 |
| Jayaprakash | 192311057 |

---

## 📄 License

This project is developed as an academic capstone project. Add an appropriate open-source license if you intend to distribute or reuse the source code publicly.

---

**CodeLens AI – Making Code Analysis Smarter, Simpler and More Interactive.**
