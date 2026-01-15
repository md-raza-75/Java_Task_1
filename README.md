# Java Task 1: Environment Setup & First Program

## Task Description
This task involves setting up Java environment, writing, compiling, and executing Java programs, and using command-line arguments.

## Steps Performed
1. Installed JDK 21.0.8 and verified with `java -version`
2. Created project structure
3. Wrote `Hello.java` and executed it
4. Wrote `HelloArgs.java` with command-line arguments
5. Compiled using `javac` and executed using `java`

## Files
- `src/Hello.java`
- `src/HelloArgs.java`
- `docs/output_hello.png`
- `docs/output_args.png`

## Commands Used


## Interview Questions & Answers
1. **JVM, JRE, JDK role?**  
   JDK = Development tools, JRE = Runtime environment, JVM = Executes bytecode.

2. **Why main() static?**  
   So JVM can call it without creating an object.

3. **Compilation vs Execution?**  
   Compilation: .java → .class using javac  
   Execution: .class → output using java

4. **What is bytecode?**  
   Platform-independent intermediate code.

5. **How Java achieves platform independence?**  
   Bytecode + JVM (Write Once, Run Anywhere).
