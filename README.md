# Campus Course & Records Manager (CCRM)
## Project Overview
CCRM is a console-based Java SE application for managing students, courses, enrollments, grades, and file operations
in an educational institute. It demonstrates key Java concepts including OOP principles, Streams, NIO.2 file API, design
patterns, and exception handling.
## How to Run
- Requires JDK 11 or later.
- Compile and run `edu.ccrm.cli.MainCLI` from the command line or Eclipse.
- Follow menu prompts for operations.
## Java Evolution (Timeline)
- 1995: Java 1.0 released
- 2006: Java 6 introduced improvements
- 2014: Java 8 introduced Streams, Lambdas, Date/Time API
- 2017: Java 9 modular system
- Present: Latest Java SE with modern features
## Java Editions Comparison
| Edition | Purpose | Platform |
|-----------|------------------------------|----------------------------|
| Java ME | Mobile and embedded devices | Limited API subset |
| Java SE | Standard desktop/server apps | Full Java API for general use|
| Java EE | Enterprise applications | Extended APIs, servers |
## Java Architecture
- **JDK:** Development tools + JRE.
- **JRE:** Java Runtime Environment for executing programs.
- **JVM:** Virtual Machine interpreting bytecode on host OS.
## Installation on Windows
1. Download JDK from official website.
2. Run installer and follow prompts.
3. Configure `JAVA_HOME` environment variable.
4. Add `bin` directory to PATH.
5. Verify installation: `java -version` (see screenshots).
## Eclipse Setup
1. Create a new Java project.
2. Add source folders matching package structure.
3. Set main class to `edu.ccrm.cli.MainCLI`.
4. Run the project from Eclipse.
(Screenshots included)
## Features Demonstrated
- Variables, operators, and precedence (with code comments).
- Decision making: if-else, nested if, switch-case.
- Loops: while, do-while, for, enhanced for.
- Arrays and sorting with `Arrays` class.
- String manipulation methods.
- OOP: Encapsulation, inheritance, abstraction, polymorphism.
- Access modifiers and constructors.
- Immutability with final fields.
- Nested classes (static and inner).
- Interfaces with default methods and diamond problem.
- Lambdas, functional interfaces, predicates, anonymous inner classes.
- Enums with constructors.
- Upcasting/downcasting with instanceof.
- Overloading and overriding methods.
- Singleton and Builder design patterns.
- Checked and unchecked exceptions with try/catch/finally.
- Custom exceptions example.
- Assertions usage.
- File I/O with NIO.2 Path and Files.
- Stream API for filtering and aggregation.
- Date/Time API for timestamps.
- Recursive file utilities.
## Syllabus to Code Mapping
| Topic | Location (Class/Package) |
|----------------------|--------------------------------------|
| Inheritance & OOP | edu.ccrm.domain.Person, Student |
| Exception Handling | edu.ccrm.service (custom exceptions) |
| File Operations | edu.ccrm.io (ImportExportService) |
| Streams & Lambdas | edu.ccrm.service or util (filters) |
| Design Patterns | edu.ccrm.config.AppConfig, Course.Builder |
## Notes on Assertions
Assertions are enabled during runtime with `-ea` JVM option.
## Acknowledgements
- Java official docs
- Tutorials on Streams and NIO.2
- Design pattern references
