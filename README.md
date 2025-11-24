# Campus Course & Records Manager (CCRM)

A comprehensive console-based Java SE application designed to manage Students, Courses, Enrollments, Grades, Transcripts, and File Operations (import/export/backup). This project demonstrates core Java language features, OOP principles, modern APIs, and enterprise design patterns.

---

## Features

- **Student Management**: Add, update, list, and deactivate student records
- **Course Management**: Create courses with builder pattern, manage course rosters
- **Enrollment System**: Enroll students, record grades, calculate GPA
- **Transcript Generation**: Generate comprehensive student transcripts
- **Data Import/Export**: CSV-based data import and export functionality
- **Backup System**: Automated backup with timestamped folders and recursive directory operations
- **Reporting**: GPA distribution analysis and top student rankings

---

## Quick Start

### Prerequisites
- JDK 17 or higher installed and configured on PATH

### Compilation

**PowerShell:**
```powershell
mkdir out
javac -d out -encoding UTF-8 $(Get-ChildItem -Recurse src\main\java\*.java | ForEach-Object { $_.FullName })
```

**Command Prompt:**
```cmd
mkdir out
for /R %f in (src\main\java\*.java) do @set files=%files% "%f"
javac -d out -encoding UTF-8 %files%
```

### Execution
```bash
java -cp out edu.ccrm.cli.Main
```

### Enable Assertions (Optional)
```bash
java -ea -cp out edu.ccrm.cli.Main
```

---

## Application Workflow

1. **Initialization**: AppConfig (Singleton) loads configuration and creates necessary directories (data/export/backup)
2. **Menu Navigation**: Interactive CLI menu for all operations
3. **Core Operations**:
   - Manage students and courses
   - Process enrollments and record grades
   - Generate transcripts demonstrating polymorphism
   - Export data to CSV format
   - Create timestamped backups using NIO.2
4. **Reporting**: View GPA distributions and top performers

---

## Project Architecture

### Package Structure

- **edu.ccrm.cli** – Command-line interface and user input handling
- **edu.ccrm.domain** – Core domain models
  - Person (abstract base class)
  - Student, Instructor (inheritance)
  - Course (Builder pattern with nested classes)
  - Enrollment, Grade (enum), Semester (enum)
  - Name (immutable value object)
  - Transcript (Builder pattern)
- **edu.ccrm.service** – Business logic layer with interface-based design
  - StudentService, CourseService, EnrollmentService, TranscriptService
  - In-memory implementations
- **edu.ccrm.io** – File operations
  - ImportExportService (CSV handling)
  - BackupService (NIO.2 file operations)
- **edu.ccrm.util** – Utility classes
  - Validators
  - Comparators (lambda expressions)
  - RecursionUtils
  - Diamond problem demonstration
- **edu.ccrm.config** – Configuration management
  - AppConfig (Singleton)
  - DataStore (Singleton)

---

## Java Concepts Demonstrated

### Object-Oriented Programming
- **Encapsulation**: Private fields with public getter/setter methods
- **Inheritance**: Person → Student/Instructor hierarchy with `super` keyword usage
- **Abstraction**: Abstract Person class defining common behavior
- **Polymorphism**: Base-type references, overridden methods, runtime method dispatch

### Advanced OOP Features
- **Access Modifiers**: Appropriate use of private/protected/default/public
- **Immutability**: Name class with final fields and defensive copying
- **Nested Classes**: Course contains static nested DepartmentInfo and inner Roster class
- **Anonymous Classes**: Callback demonstration in CLI

### Interfaces & Functional Programming
- **Interface Design**: Service layer interfaces with multiple implementations
- **Functional Interfaces**: Predicate for search/filter operations
- **Lambda Expressions**: Comparators and stream predicates
- **Diamond Problem**: Explicit resolution with default methods

### Design Patterns
- **Singleton Pattern**: AppConfig and DataStore for single-instance management
- **Builder Pattern**: Course.Builder and Transcript.Builder for complex object construction

### Enumerations
- **Semester**: Academic term definitions
- **Grade**: Grade values with fields, constructors, and grade point calculations

### Type System & Casting
- **Upcasting/Downcasting**: Type conversions with instanceof checks
- **Method Overriding**: Polymorphic behavior implementation
- **Method Overloading**: Multiple method signatures

### Exception Handling
- **Built-in Exceptions**: Checked and unchecked exception handling
- **Custom Exceptions**: 
  - DuplicateEnrollmentException
  - MaxCreditLimitExceededException
- **Exception Control**: try/catch/multi-catch/finally blocks, throw/throws keywords
- **Assertions**: Runtime invariant checking

### Modern Java APIs
- **File I/O (NIO.2)**: Path, Files, Streams for file operations
- **Directory Operations**: walk(), copy(), move() with recursive processing
- **Date/Time API**: LocalDate and LocalDateTime for timestamping

### Core Language Features
- **Primitive & Reference Types**: Comprehensive usage
- **Operators**: Arithmetic, logical, relational with precedence documentation
- **Control Flow**: if/else/switch statements, ternary operator
- **Loops**: while, do-while, for, enhanced for-each
- **Jump Statements**: break, continue, labeled break
- **Arrays**: Declaration, manipulation, Arrays.sort(), Arrays.binarySearch()
- **Strings**: Manipulation methods (substring, split, join, equals, compareTo)
- **Streams API**: Filtering, mapping, collecting operations

---

## Java Platform Evolution

### Key Milestones
- **1995**: Java 1.0 – "Write Once, Run Anywhere" philosophy
- **1998–2006**: Java 2 Platform (J2SE/J2EE/J2ME) – Collections Framework, Swing
- **2004**: Java 5 – Generics, Enumerations, Annotations, Autoboxing
- **2011**: Java 7 – NIO.2, try-with-resources, diamond operator
- **2014**: Java 8 – Lambda expressions, Stream API, Date/Time API
- **2017+**: Java 9–17 – Module system, var keyword, records, sealed classes

### Long-Term Support (LTS) Versions
Java 8, 11, 17, 21

---

## Java Editions Explained

### Java ME (Micro Edition)
- **Purpose**: Embedded and mobile devices with resource constraints
- **Features**: Micro editions, profiles for specific device categories
- **Use Cases**: IoT devices, feature phones, embedded systems

### Java SE (Standard Edition)
- **Purpose**: Core Java platform for general-purpose computing
- **Features**: Complete JDK, standard libraries, desktop/CLI applications
- **Use Cases**: Desktop applications, command-line tools, standalone programs

### Java EE / Jakarta EE (Enterprise Edition)
- **Purpose**: Enterprise-grade server-side applications
- **Features**: JPA, EJB, Servlets, JSF, CDI, JAX-RS
- **Use Cases**: Web applications, RESTful services, microservices
- **Deployment**: Application servers (Tomcat, WildFly, WebLogic)

---

## JDK, JRE, and JVM

### Component Breakdown

**JVM (Java Virtual Machine)**
- Runtime execution engine for Java bytecode
- Platform-specific implementation
- Memory management and garbage collection

**JRE (Java Runtime Environment)**
- JVM + Standard class libraries
- Required to run Java applications
- Does not include development tools

**JDK (Java Development Kit)**
- JRE + Development tools
- Includes: javac (compiler), jar, javadoc, debugger
- Required for Java development

### Development Workflow
1. Write Java source code (.java files)
2. Compile with javac (JDK) → bytecode (.class files)
3. Execute with java (JRE/JVM) → running application

---

## Windows Installation & Configuration

### Installation Steps

1. **Download JDK**
   - Visit official vendor site (Oracle, Microsoft Build of OpenJDK, Adoptium)
   - Download JDK 17 or higher for Windows (x64)

2. **Install JDK**
   - Run installer
   - Note installation path (e.g., `C:\Program Files\Java\jdk-17`)

3. **Configure Environment Variables**
   - Open System Properties → Environment Variables
   - Create `JAVA_HOME` variable pointing to JDK installation directory
   - Add `%JAVA_HOME%\bin` to PATH variable

4. **Verify Installation**
   ```cmd
   java -version
   javac -version
   ```

---

## Eclipse IDE Setup

### Project Configuration

1. **Create Project**
   - File → New → Java Project
   - Project name: `ccrm`
   - Select JRE: JavaSE-17 or higher

2. **Configure Source**
   - Add `src/main/java` to build path
   - Configure as source folder

3. **Create Run Configuration**
   - Run → Run Configurations
   - Main class: `edu.ccrm.cli.Main`
   - Apply and Run

4. **Capture Screenshots**
   - Java version output
   - Eclipse project structure
   - Running application menus
   - Export/Backup folder structure

---

## CLI Usage Guide

### Main Menu Options

1. **Student Management**
   - Add new students
   - List all students
   - Update student information
   - Deactivate students

2. **Course Management**
   - Create courses
   - List available courses
   - Update course details

3. **Enrollment & Grades**
   - Enroll students in courses
   - Unenroll students
   - Record grades
   - Calculate GPA

4. **Reports**
   - GPA distribution analysis
   - Top students ranking

5. **Import/Export**
   - Import students from CSV
   - Import courses from CSV
   - Export current data

6. **Backup Operations**
   - Create timestamped backups
   - Calculate recursive directory size

---

## Documentation & Screenshots

### Required Screenshots

Place screenshots in `screenshots/` directory:

- `01-java-version.png` – Output of `java -version` and `javac -version`
- `02-eclipse-setup.png` – Eclipse project structure and configuration
- `03-program-running.png` – Application main menu and operations
- `04-exports-backups-structure.png` – Generated export and backup folders

---

## Concept Implementation Map

| Syllabus Topic | Implementation Location |
|----------------|-------------------------|
| Encapsulation | edu.ccrm.domain.* (private fields + accessors) |
| Inheritance | Person → Student/Instructor hierarchy |
| Abstraction | Abstract Person class |
| Polymorphism | Service interfaces, transcript printing |
| Singleton | AppConfig, DataStore |
| Builder | Course.Builder, Transcript.Builder |
| Enums | Grade, Semester |
| Exceptions | edu.ccrm.service.exceptions.*, CLI error handling |
| NIO.2 | edu.ccrm.io.* (file operations) |
| Streams | Service filtering, report generation |
| Recursion | RecursionUtils |
| Lambdas | Comparators, predicates in services |
| Arrays | Report generation with sorting |
| Assertions | Domain/service constructors |

---

## License

Educational demonstration project for learning Java concepts.

---

## Contributing

This is an educational project. Feel free to fork and extend for learning purposes.