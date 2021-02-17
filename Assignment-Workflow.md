# Assignment Workflow

## Before Assigning
1. Write any documentation, including handouts
2. Assemble the files for the assignment template repository:
    - the assignment handout (see **assignment/assignment.pdf**) with tasks, input cases, and output cases, as well as any desired instructional narrative. Remember to include a grading rubric for each task (e.g. point value, any partial credit conditions, etc.)
    - a header file (see **assignment/functions.h**) with all function prototypes that must be implemented. This header should itself include any required headers.
    - a basic test suite (see **assignment/test.c**) that the students can use to test their implementations against the inputs and outputs in the handout. Note that you will have to hardcode the expected outputs since you probably won't have the solutions library (see _During Assignment_ below).
    - a Makefile (see **assignment/Makefile**) that you will also use to build their code. Initially you might provide a complete Makefile, but later in the course you can provide an increasingly sparse skeleton as they learn how to use Make, the compiler, the linker, etc.
3. Create the Github Classroom assignment, see below.
4. Create the Blackboard/MyCourses assignment. This assignment should give the link to accept the Github Classroom assignment. Remind the students not to submit any code here, only the SHA hash identifying the commit that should be checked out for grading.

### Creating a Github Classroom Assignment

### Namespacing
- The students may not use function names whose identifier begins with an underscore (see **assignment/_functions.c**).
- The students may not put any `main()` function in their implementation file (e.g. **functions.c**, because it will cause a compile time error `multiple definition of 'main'`) or put any function implementation in the test suite source code (because you will clobber that file at grading time). If they want a `main()` function, they should put it in another file that you will not link to the test suite, i.e. create a **main.c** file and add a rule to **Makefile**.

## During Assignment
1. Expand the test cases in the test suite to fully test the implementation of each function. A good rule of thumb is to have enough test cases to cover the point value of the task.
2. Answer student questions or requests for clarification. You can do this by direct email, a class message board, Slack/Mattermost, or by having students open issues on their repository.
3. Create a static linked library (see **libfunctions.a** produced by **assignments/Makefile**)

## After the Deadline
1. Use **scripts/classroom-clone.sh** to clone all repositories in the classroom's assignment.
2. Replace the existing test suite source code with your expanded test suite.
3. Add the static linked library.
4. Use **scripts/classroom-grade.sh** to run the test suite in each repository.
5. Commit the expanded test suite and the log file from **scripts/classroom-grade.sh**. Do not commit the static linked library because the students can use that to reverse engineer the solutions.