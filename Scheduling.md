This subpage deals with all things related to the actual scheduling process. Section 1 introduces and - to a certain extent - formalizes the underlying scheduling problem. In section 2, the structure and functionality of the `scheduling` Python package are described. Section three explains the algorithms used to produce an optimized solution and section 4 touches on the data structures facilitating the process. Finally, section 5 presents a basic evaluation of the scheduling process w.r.t. solution quality and performance.   

## 1. Scheduling problem

### 1.1. Context and configuration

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

### 1.2. Input

The module, assessor, and student of each exam are known inputs to the scheduling problem because they are determined simply by module sign-ups prior to the scheduling process.

Furthermore, all assessors and helpers are required to specify the block slots they are available for (e.g., Monday 10-13, Tuesday 10-13 + 14-17, ...). 

The duration of an exam is determined by the module and the exam type ("standard" or "alternative"). These module-specific durations may change between assessment phases.

### 1.3. Objective/Output  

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

| Module name  | Tasks |
| ------------- | ------------- |
| `schedulers`  | Management and orchestration of the scheduling process  |
| `input_collectors`  | Input collection to working memory for scheduling purposes  |
| `evaluators`  | Feasibility and quality evaluation of schedules  |
| `algorithms/base`  | Abstract base class for algorithm implementations  |
| `algorithms/random`  | Utility classes for pseudo-random initialization  |
| `algorithms/back_tracking`  | Implementation of back-tracking algorithm for construction of initial solutions  |
| `algorithms/tabu_search`  | Implementation of the Tabu Search (TS) meta heuristic for schedule optimization  |
| `helpers`  | Assignment of helpers to complete schedules  |
| `output_writers`  | Conversion of in-memory schedule to useful output formats  |

The class design is based on clean code principles, such as maintainability and extensibility. For example, some interfaces and requirements are defined in the form of abstract base classes (like `ConflictSearch` in `evaluators.py` or `BaseAlgorithm` in `algorithms/base.py`). Other classes extend these abstract base classes with concrete implementations. This allows for dependency inversion in the classes that make use of, e.g., a concrete algorithm class: rather than instantiating a `TabuSearch` instance, the `Scheduler` class in `schedulers.py` excepts any class that has inherited from `BaseAlgorithm` - and is therefore guaranteed to possess a `run` method.

Such a design makes it easy to extend the system by implementing further children of the abstract base classes (e.g., an `AntOptimizationAlgorithm`). Moreover, it makes the code more testable, as dependencies can easily be mocked out. 

## 3. Algorithms

### Back-Tracking

In the first step, an initial partial solution is constructed using a back-tracking algorithm guided by heuristics. The solution is partial in the sense that only blocks are assigned to time slots and assessors according to the assessor availabilities and workloads. In such a solution, it is guaranteed that all the assessor's exams can be fitted into the assigned blocks (as the number of blocks is based on the calculated workloads). It is also guaranteed that no time slot contains more blocks than the number of helpers available for that time slot. 

The relatively small problem scope allows for an exhaustive search. Hence, a failure in finding an initial solution implies that the availability input is not sufficient and no valid solution exists. 

Note that the design of the back-tracking algorithm guarantees that H1 and H2 are not violated.

### Exam assignment

In the second step, the partial solution from the back-tracking step is completed by "filling" the assigned blocks with exams that correspond to the respective block's assessor. This happens in a way that eliminates any potential violation of H3 and S4. 

All remaining constraints (H4, S1, S2, S3) represent scheduling conflicts from the perspective of the student. Until this point, none of these constraints are guaranteed to be satisfied. 

### Tabu Search

In the third step, the initial solution obtained in the previous steps is taken as a starting point in a neighborhood space that is explored using the tabu search metaheuristic.  

The selection of a suitable evaluation function is crucial. In this implementation, a penalty is calculated for a given schedule by counting the violations of the constraints H4, S1, S2, and S3. Each violation is multiplied with a constrained-specific penalty (e.g., 100 units for an S1 violation, 1 unit for an S3 violation) and all values are summed up. The objective of the tabu search algorithm is to find a schedule with minimal penalty.

How is the solution space explored? Two different neighborhood relations are defined (based on swapping entire blocks or single exams, respectively) (see [here](https://github.com/JokusPokus/assessment-scheduler/blob/7f95b4f0257af11480b2caacd4d84114e9ec308c/backend/schedule/scheduling/algorithms/tabu_search.py#L168) and [here](https://github.com/JokusPokus/assessment-scheduler/blob/7f95b4f0257af11480b2caacd4d84114e9ec308c/backend/schedule/scheduling/algorithms/tabu_search.py#L251)). Each search step involves a diversification phase and an intensification phase. 

In the diversification phase, the most conflictive block is swapped with other blocks of the same assessor (note that this assures that no violations of H1, H2, H3, or S4 can be introduced). This leads to a relatively big change in the solution space. 

Next, for each of the "block neighbors", an intensification phase takes place. First, an empty tabu list is initialized. The most conflictive student is determined and one of their exams is swapped with other exams of the same module and assessor (note that this assures that no violations of H1, H2, H3, or S4 can be introduced). All resulting "exam neighbors" are evaluated. 

Starting with the best candidate, the following procedure is applied:
1. Is the swapped exam that lead to this candidate on the tabu list? If not, pick this candidate and add the swapped exam to the tabu list. Skip steps 2 and 3.
2. If it is on the tabu list: Is the candidate's penalty the absolutely lowest penalty found so far? If yes, the so-called aspiration criterion is met and the tabu list can be ignored.
3. If it is not the absolutely best candidate found so far: Consider the next-best candidate and jump to step 1.
   
The candidate that emerges from that procedure is taken as a starting point for the next iteration of the intensification phase. In fact, the intensification procedure is repeated until a termination criterion is met, always based on the best "exam neighbor" from the previous step. 

The best solution for the block neighbor is recorded and compared against the best solutions resulting from the other block neighbors. The complete diversification-intensification process is repeated with the best solution found in the previous iteration until a global termination criterion is met.

### Helper assignment

Finally, the random helper assignment completes the scheduling process. Of course, only helpers available for a block's time slot are assigned. However, since the back-tracking step considers the number of available helpers for a slot as an upper bound for the number of blocks scheduled in that slot, the helper assignment becomes rather trivial.  

## 4. Data Structures

In this section, the reader's attention is drawn to some exemplary choices of data structures that facilitate the algorithms.

First, the tabu list is implemented as a FIFO queue with a limited size of n. Since any entry is deleted after n new entries have been recorded, using a queue is the most efficient choice with O(1) time complexity for appending and deleting entries. One could have used a regular list, but appending and deleting elements at the beginning of a list has a time complexity of O(N) (N being the list's size). 

Second, the neighborhood structures are defined by extending the native `UserList` class. This means that their behavior is almost identical to Python lists, while it can be conveniently extended. For example, a method was added to populate the neighborhood. Using such a setup increases readability.

A similar consideration took place for the internal representation of a schedule: The `Schedule` class in `schedules.py` inherits from the native `UserDict` class and can thus be treated as a Python dictionary. 

## 5. Evaluation

A basic evaluation of the chain of algorithms was conducted on the basis of real-life data. With the help of the CODE staff member responsible for assessment scheduling, an actual exam list for the first scheduling window of a previous assessment phase, actual exam durations based on the modules, and plausibly estimated assessor and helper availabilities were used as input. The algorithm suite was run 20 times on the author's machine. The resulting penalties and durations are reported here:

| Run #  | Penalty | Duration in seconds  |
| ------------- | ------------- | ------------- |
| 1 | 6 | 120 |
| 2 | 6 | 169 |
| 3 | 8 | 128 |
| 4 | 5 | 165 |
| 5 | 4 | 164 |
| 6 | 5 | 135 |
| 7 | 5 | 102 |
| 8 | 4 | 143 |
| 9 * | 770 | 1 |
| 10 | 6 | 154 |
| 11 | 6 | 103 |
| 12 | 5 | 121 |
| 13 | 4 | 103 |
| 14 | 5 | 126 |
| 15 | 5 | 139 |
| 16 | 3 | 238 |
| 17 | 6 | 139 |
| 18 | 5 | 150 |
| 19 | 5 | 132 |
| 20 | 3 | 141 |

\* considered outlier

**Average penalty (without outlier): 5**

**Average time (without outlier): 141 s**

Given that the scheduling process currently takes weeks rather than minutes, the durations seem absolutely acceptable. The penalties show that on no occasion but outlier #9 a student would have two exams on the same day, which already seems to be a great improvement (judging from personal experience). Moreover, some of the settings (such as relatively restrictive termination criteria) could be changed in favor of solution quality, thus sacrificing a bit of the not-so-important resource time.

The outlier run #9 shows that the algorithm needs to be made even more robust to corner cases. For example, if the most conflictive block is also its assessor's only block, the `BlockNeighborhood` will be empty and the search will stop. In practice, this is not really relevant because the process can just be triggered again. However, this case can easily be dealt with in the next project iteration.
 
To make more sense of the evaluation data, the next step would be to compare them to previous results of manual scheduling. The data is already available to the author, but for time reasons, it was not possible to implement the evaluation of a CSV schedule (as opposed to an in-memory `Schedule` object) yet. 