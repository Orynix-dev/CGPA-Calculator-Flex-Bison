# CGPA Calculator using Flex and Bison

## Compiler Design Workshop – Flex & Bison

### Student Details

- **Name:** Sridhar C
- **Register Number:** 212225040425
- **Department:** Computer Science and Engineering (CSE)
- **Subject:** Compiler Design

---

## Project Overview

This project implements a menu-driven **CGPA Calculator** using **Flex and Bison** as part of the Compiler Design Workshop.

The application allows users to enter subject grades and credits for multiple semesters. It calculates the GPA for each semester and the final CGPA based on the grades and credits entered.

## Technologies Used

- **Flex** – Lexical Analysis
- **Bison** – Syntax Analysis
- **C Language** – Program implementation
- **GCC** – Compilation

## Grade Point System

| Grade | Grade Point |
|---|---:|
| O | 10 |
| A+ | 9 |
| A | 8 |
| B+ | 7 |
| B | 6 |
| C | 5 |
| P | 4 |
| F | 0 |

## Features

- Menu-driven interface
- Add multiple subjects
- Enter subject grades and credits
- Calculate semester-wise GPA
- Calculate final CGPA across semesters
- Grade validation through lexical analysis

## GPA and CGPA Formulas

**GPA:**

\[
GPA = \frac{\sum (Grade\ Point \times Credit)}{\sum Credits}
\]

**CGPA:**

\[
CGPA = \frac{\sum (Semester\ Grade\ Points \times Credits)}{\sum Total\ Credits}
\]

## Project Structure

```text
CGPA-Calculator-Flex-Bison/
│
├── cgpa.l
├── cgpa.y
├── README.md
└── cgpa.exe
```

## How to Compile and Run

Make sure Flex, Bison, and GCC are installed.

### Step 1: Generate the Bison Parser

```bash
bison -d cgpa.y
```

### Step 2: Generate the Flex Scanner

```bash
flex cgpa.l
```

### Step 3: Compile the C Files

```bash
gcc cgpa.tab.c lex.yy.c -o cgpa.exe
```

### Step 4: Run the Program

On Windows PowerShell:

```powershell
.\cgpa.exe
```

## Menu Options

| Option | Description |
|---|---|
| 1 | Add Subject |
| 2 | Next Semester |
| 3 | Finish Program |

## Sample Input

```text
1
A 4
1
A 6
2
1
O 3
1
O 3
3
```

## Expected Output

```text
Semester 1 GPA = 8.00
Semester 2 GPA = 10.00
Final CGPA = 8.75
```

## Learning Outcomes

- Understanding lexical analysis using Flex.
- Understanding syntax analysis using Bison.
- Learning how tokens are passed from Flex to Bison using `yylval`.
- Implementing grammar rules and semantic actions.
- Applying GPA and CGPA calculation logic using C.

---

## Result

The CGPA Calculator was developed using Flex and Bison with a menu-driven interface. It accepts grades and credits for multiple semesters and calculates semester-wise GPA and final CGPA.

---

**Developed by:** Sridhar C  
**Register Number:** 212225040425  
**Department:** Computer Science and Engineering (CSE)