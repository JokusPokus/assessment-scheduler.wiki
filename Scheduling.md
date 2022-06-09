This subpage deals with all things related to the actual scheduling process. Section 1 introduces and - to a certain extent - formalizes the underlying scheduling problem. In section 2, the structure and functionality of the `scheduling` Python package are described. Section three explains the algorithms used to produce an optimized solution and section 4 touches on the data structures facilitating the process. Finally, section 5 presents a basic evaluation of the scheduling process w.r.t. solution quality and performance.   

## 1. Scheduling problem

### Context and configuration

At CODE University, there is one regular oral assessment phase per semester. An assessment phase contains a number of oral exams. Each oral exam has the following defining attributes:
* A module
* An assessor
* A student (all assessments considered here are one-on-one)
* A helper
* A start time
* An end time

Due to different hand-in requirements, modules can be split into three groups. Each group of modules - or rather the respective exams - is scheduled independently of the other groups and at different times. Therefore, an assessment phase contains three scheduling "windows" that each present an independent scheduling problem.

Exams are scheduled in blocks (usually with a duration of 3 hours) that may start at certain predefined times (e.g., 10 a.m. or 1 p.m.) on any day within the window. A block is bound to exactly one assessor and one helper. Moreover, a block is based on a "block template" that defines relative exam start times and leaves break slots. Consider the following examples of block templates:

    +-----------------+      +-----------------+
    |   20 min exam   |      |   30 min exam   |
    |   20 min exam   |      |   30 min exam   |
    |   20 min exam   |      |   30 min exam   |
    |   20 min break  |      |   30 min break  |
    |   20 min exam   |      |   30 min exam   |
    |   20 min exam   |      |   30 min exam   |
    |   20 min break  |      +-----------------+
    |   20 min exam   |
    |   20 min exam   |
    +-----------------+

### 1.1. Input

The module, assessor, and student of each exam are known inputs to the scheduling problem because they are determined simply by module sign-ups prior to the scheduling process.

Furthermore, all assessors and helpers are required to specify the block slots they are available for (e.g., Monday 10-13, Tuesday 10-13 + 14-17, ...). 

The duration of an exam is determined by the module and the exam type ("standard" or "alternative"). These module-specific durations may change between assessment phases.

### 1.2. Objective/Output  

The objective of the scheduling process is to assign precisely one helper and a start time (the end time is trivially determined by start time and exam length) to each exam - subject to various hard constraints, where any single violation makes a solution invalid:

* **H1:** No assessor or helper can be scheduled for a slot that they are not available for.
* **H2:** No assessor or helper can be scheduled for two or more overlapping slots.
* **H3:** Each exam needs to take place at a valid slot within one of the assessor's exam blocks (valid means that it is in line with the block's template).
* **H4:** No student can be scheduled for two or more exams with overlapping times.

If the objective is reached without violating any of H1-H4, the solution is considered feasible. However, feasible solutions vary in terms of convenience and practicality for all people involved, such that it is desirable to find an **optimal** feasible solution. Each solution can be assigned a penalty for violating soft constraints. The preferred solution is the one with the lowest penalty value.

The following soft constraints are considered:

* **S1:** There shall be at least 3 hours between two exams of the same student.
* **S2:** Two exams of the same student shall not take place on the same day.
* **S3:** Two exams of the same student shall not take place on two consecutive days.
* **S4:** In any given block, two exams of the same module shall not have one or more exams of a different module between them.   

## 2. `scheduling` package

To solve the scheduling problem, a Python package `scheduling` was created. It contains the following modules:



## 3. Algorithms

## 4. Data Structures

## 5. Evaluation

