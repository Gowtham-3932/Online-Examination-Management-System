# P07: Online Examination Management System

**Team:** Byte Coders (3 members)
**Course:** Advanced Object-Oriented Programming (AOOP)
**Language:** Java 17+, Java Standard Library only (Phase 1)
**Final submission:** 30 December 2026 (`v1.0` tag)
**Live demo:** 5 January 2027

> This is a design document. It describes what the system is to do and how it is to be built. Update it if the code diverges.

## Contents

1. [Pain Points Solved](#1-pain-points-solved)
2. [Project Description](#2-project-description)
3. [Deliverables](#3-deliverables)
4. [Technologies Used](#4-technologies-used)
5. [Architecture](#5-architecture)

---

## 1. Pain Points Solved

### 1.1 Administrative overhead and human error

| Manual workflow problem | Consequence | System response |
|---|---|---|
| Hand grading every script | Slow results, fatigue errors | Automatic marking on submission |
| Hand tallying totals | Addition and transcription mistakes | Totals computed with `BigDecimal` |
| Negative marking applied by eye | Inconsistent deductions | One `GradingStrategy` applied to every attempt in an exam |
| Rank lists built in spreadsheets | Wrong sort order, ad hoc tie handling | `RankingService` with a fixed tie rule |

### 1.2 Question management chaos

- Single-answer MCQ, multiple-answer MCQ and True/False items are mixed in documents with no type information.
- Answer keys live apart from the questions and drift out of sync.
- Reusing a question means copy and paste, which creates divergent copies.

The system keeps one **question bank**. Each question has an ID, type, topic, options and validated answer key. Exams reference questions by ID.

### 1.3 Exam integrity and fairness

| Risk | Control | Phase |
|---|---|---|
| A student attempts an exam twice | Unique `(studentId, examId)` key, checked atomically | 1 |
| Different marking rules for different students | Grading policy stored on the exam | 1 |
| No record of who did what | Append-only `audit.log` | 1 |
| Questions edited after students sit an exam | Questions used by a published exam are locked | 1 |
| Answer key visible to the student | Student-facing `QuestionView` carries no key | 1 |
| Late submission | Deadline checked in the service layer | 1 |
| Time runs out while the student is idle | Timer thread auto-submits | 2 |
| Neighbouring students copy by position | Per-student question shuffling | 2 |

### 1.4 The engineering pain point: rigid code

A naive procedural solution has one large class, parallel arrays, `switch (type)` repeated in every method, file parsing inside menu code and `System.out` inside business logic.

| Change request | Procedural code | This design |
|---|---|---|
| Add a question type | Edit every `switch` | Add a `Question` subclass, a factory and a codec mapping |
| Add a grading policy | Edit the marking loop | Add a `GradingStrategy` and register it |
| Replace files with a database | Rewrite logic mixed with I/O | Add new `Repository` implementations |
| Add a web interface | Rewrite, because logic is tied to the console | Add an HTTP adapter that calls the same facade |

---

## 2. Project Description

### 2.1 Executive summary

The Online Examination Management System lets faculty maintain a question bank, compose timed exams and publish them. Students attempt each published exam once. The system marks attempts automatically, optionally applies negative marking, and produces scores, percentages and rank lists. Data persists in local files.

Phase 1 is a console application with a reusable core engine. Phase 2 adds delivery channels and bonus features around that core.

### 2.2 Phase 1: core Java engine (Eclipse)

#### Domain model

`Question` (abstract), `SingleChoiceQuestion`, `MultipleChoiceQuestion`, `TrueFalseQuestion`, `Exam`, `ExamItem`, `Attempt`, `Result`, `Student`.

#### Console CLI

```text
=== Byte Coders Examination System ===
1. Faculty menu
2. Student menu
0. Exit

Faculty menu                      Student menu
1. Add question                   1. List available exams
2. List / search questions        2. Start or resume exam
3. Update question                3. View my result
4. Delete question                0. Back
5. Create exam
6. Publish exam
7. View rank list
0. Back
```

Role selection in Phase 1 is a menu choice, not authentication.

#### Question bank (CRUD)

- Create, list, search by topic or type, update and delete.
- Validation rules:

| Type | Options | Correct answers |
|---|---|---|
| Single-answer MCQ | At least 2 | Exactly 1 |
| Multiple-answer MCQ | At least 2 | At least 1 |
| True/False | Fixed: `True`, `False` | Exactly 1 |

- A question referenced by a published exam cannot be updated or deleted.

#### Exam creation

- Select questions, assign marks to each and set the duration in minutes.
- Choose standard or negative marking.
- `ExamBuilder` rejects empty exams, duplicate questions, non-positive marks, non-positive duration and penalty fractions outside 0 to 1.
- Lifecycle: `DRAFT` → `PUBLISHED`. Only published exams can be attempted.

#### Attempt lifecycle and duplicate prevention

```mermaid
stateDiagram-v2
    [*] --> IN_PROGRESS : start
    IN_PROGRESS --> IN_PROGRESS : save answer / resume
    IN_PROGRESS --> SUBMITTED : student submits or deadline passes
    SUBMITTED --> EVALUATED : result stored
    EVALUATED --> [*]
```

- Starting an exam reserves the `(studentId, examId)` key immediately, so an abandoned attempt still counts.
- Each answer is saved as it is given. After a crash, the student resumes the same attempt if time remains.
- A second start after submission raises `DuplicateAttemptException`.
- The deadline is `startedAt + duration`. In Phase 1 it is checked whenever an answer is saved or the attempt is submitted. A late answer is rejected, earlier answers are submitted, and `TimeExpiredException` is raised.

#### Evaluation engine

Let `m` be the marks for a question and `p` the penalty fraction.

| Response | Standard | Negative marking |
|---|---|---|
| Exactly correct | `+m` | `+m` |
| Wrong | `0` | `−p × m` |
| Unanswered | `0` | `0` |

Policy decisions:

- Multiple-answer questions are all-or-nothing. There is no partial credit.
- The exam total is floored at 0.
- `percentage = score / maxScore × 100`, rounded half-up to 2 decimals.

#### Worked example (seed exam, `p = 0.25`)

Marks: Q1 = 4, Q2 = 4, Q3 = 2. Maximum = 10.

| Student | Q1 | Q2 | Q3 | Score | Percentage | Rank |
|---|---|---|---|---|---|---|
| S1 | +4 | +4 | +2 | 10.00 | 100.00 | 1 |
| S2 | +4 | −1 | +2 | 5.00 | 50.00 | 2 |
| S3 | −1 | 0 (blank) | −0.5 | 0.00 (raw −1.50) | 0.00 | 3 |

#### Ranking and results

- Rank by score, descending.
- Equal scores share a rank using competition ranking (1, 2, 2, 4).
- Tied rows are listed by submission time, then student ID. This ordering does not change the rank.

#### File persistence

- Delimited UTF-8 text is the default, because seed data stays readable and diffs cleanly in Git.
- All reserved characters are escaped by one `LineCodec` utility.
- Writes go to a temporary file which then replaces the original, reducing the risk of a half-written file.
- Java Serialization can be added as another `Repository` implementation without changing services.

### 2.3 Phase 2: planned extensions

| Extension | Design |
|---|---|
| Faculty and Student authentication | `AuthService`, salted PBKDF2 password hashes (`javax.crypto`), role checks before facade calls |
| Backend API | JDK `com.sun.net.httpserver.HttpServer` adapter over the facade |
| Web frontend | HTML, CSS and JavaScript served as static files |
| Countdown timer (bonus) | `ScheduledExecutorService` calls auto-submit at the deadline; submission is idempotent |
| Question shuffling (bonus) | Order seeded from `(studentId, examId)`, so a resumed attempt shows the same order |
| Question-wise analytics (bonus) | Correct, wrong and skipped counts and percent correct per question |

### 2.4 User journey

```mermaid
flowchart LR
    A[Faculty creates questions] --> B[Faculty composes exam]
    B --> C[Faculty publishes exam]
    C --> D[Student starts attempt]
    D --> E{Attempt already submitted?}
    E -- Yes --> F[DuplicateAttemptException]
    E -- No --> G[Student answers questions]
    G --> H[Submit or time expires]
    H --> I[Queued for evaluation]
    I --> J[Auto-marking]
    J --> K[Result stored]
    K --> L[Rank list]
```

### 2.5 Feature to rubric mapping

Each feature is listed against its primary category. Code Quality, Documentation and Presentation apply across the whole project.

| Feature | Type | Primary rubric category | Also supports |
|---|---|---|---|
| Question bank with three types | Mandatory | Functionality (40) | Code Quality (20) |
| Exam creation with marks and duration | Mandatory | Functionality (40) | Code Quality (20) |
| Attempts and self-marking | Mandatory | Functionality (40) | Demo (15) |
| Negative marking | Mandatory (optional per exam) | Functionality (40) | Code Quality (20) |
| Score, percentage, rank list | Mandatory | Functionality (40) | Demo (15) |
| Duplicate-attempt prevention | Mandatory | Functionality (40) | Demo (15) |
| File persistence behind an interface | Mandatory | Code Quality (20) | Functionality (40) |
| Packages, OOP, custom exceptions, Collections | Mandatory | Code Quality (20) | Documentation (15) |
| Countdown timer with auto-submit | Bonus | Innovation (10) | Demo (15) |
| Per-student shuffling | Bonus | Innovation (10) | Demo (15) |
| Question-wise analytics | Bonus | Innovation (10) | Demo (15) |
| Authentication and web interface | Planned extension | Innovation (10) | Demo (15) |

---

## 3. Deliverables

### 3.1 Source code

- [ ] Eclipse Java project that imports without errors
- [ ] Java 17+ sources organised under `com.bytecoders.exam`
- [ ] Inheritance hierarchy, interfaces, abstract classes and custom exceptions
- [ ] Zero external dependencies, with no Maven or Gradle
- [ ] Plain-Java test runner under `test/`

### 3.2 Persistence and sample data

- [ ] `data/seed/questions.txt`: at least 10 questions covering all three types
- [ ] `data/seed/exams.txt`: one negative-marking exam and one standard exam
- [ ] `data/seed/attempts.txt` and `results.txt`: three completed attempts matching the worked example
- [ ] On first run, seed files are copied to `data/` if no working files exist. Git ignores the working files.

Core seed records:

```text
# questions.txt : id|type|topic|text|options|correctIndexes
Q1|SINGLE_CHOICE|Java|Which keyword prevents subclassing?|static;final;abstract;private|1
Q2|MULTIPLE_CHOICE|Collections|Which are interfaces?|List;Set;HashMap;Queue|0;1;3
Q3|TRUE_FALSE|OOP|An abstract class can be instantiated directly.|True;False|1

# exams.txt : id|title|durationMinutes|policy|penaltyFraction|status|questionId:marks
E1|Java Basics|10|NEGATIVE|0.25|PUBLISHED|Q1:4;Q2:4;Q3:2

# attempts.txt : id|studentId|examId|status|startedAt|deadline|submittedAt|answers
A1|S1|E1|EVALUATED|2026-12-28T04:00:00Z|2026-12-28T04:10:00Z|2026-12-28T04:06:00Z|Q1=1;Q2=0,1,3;Q3=1
A2|S2|E1|EVALUATED|2026-12-28T04:00:00Z|2026-12-28T04:10:00Z|2026-12-28T04:07:00Z|Q1=1;Q2=0,1;Q3=1
A3|S3|E1|EVALUATED|2026-12-28T04:00:00Z|2026-12-28T04:10:00Z|2026-12-28T04:08:00Z|Q1=0;Q3=0

# results.txt : attemptId|studentId|examId|score|maxScore|percentage|submittedAt
A1|S1|E1|10.00|10|100.00|2026-12-28T04:06:00Z
A2|S2|E1|5.00|10|50.00|2026-12-28T04:07:00Z
A3|S3|E1|0.00|10|0.00|2026-12-28T04:08:00Z
```

Lines beginning with `#` are comments and are skipped by the loader.

### 3.3 Documentation

- [ ] `README.md`: prerequisites, Eclipse import, CLI commands, seed data reset
- [ ] `PROJECT_OVERVIEW.md` (this file)
- [ ] UML class diagram and package diagram under `docs/`
- [ ] Design pattern and SOLID justification matrix (Sections 5.7 and 5.8)
- [ ] Test cases and captured console transcripts under `docs/`

#### Setup and run

**Eclipse:** `File` → `Import` → `General` → `Existing Projects into Workspace` → select the cloned folder. Set the JDK to 17 or later, then run `Main.java` as a Java Application.

**Linux or macOS:**

```bash
javac --release 17 -d out $(find src -name "*.java")
java -cp out com.bytecoders.exam.ui.Main
```

**Windows PowerShell:**

```powershell
javac --release 17 -d out (Get-ChildItem -Recurse -Filter *.java src).FullName
java -cp out com.bytecoders.exam.ui.Main
```

Run both from the project root, because data paths are relative.

#### Minimum test cases

| ID | Scenario | Expected outcome |
|---|---|---|
| T01 | All answers correct | 10.00, 100.00% |
| T02 | One wrong answer under negative marking | Penalty of `0.25 × m` |
| T03 | Raw total below zero | Score 0.00 |
| T04 | Unanswered question | No penalty |
| T05 | Partly correct multiple-answer selection | Treated as wrong |
| T06 | Second attempt after submission | `DuplicateAttemptException` |
| T07 | Same, after application restart | `DuplicateAttemptException` |
| T08 | Single-answer question with two keys | `InvalidQuestionException` |
| T09 | Unknown exam ID | `ExamNotFoundException` |
| T10 | Answer after the deadline (fake `Clock`) | `TimeExpiredException`, saved answers submitted |
| T11 | Tied scores | Ranks 1, 2, 2, 4 |
| T12 | Text containing `\|` or `;` | Survives save and reload |
| T13 | Non-numeric or out-of-range menu input | Message and re-prompt, no crash |

#### Expected console output (illustrative, replace with a captured run)

```text
Exam: Java Basics (E1) | 10 minutes | Negative marking: 0.25
Rank  Student  Score   Percentage
1     S1       10.00   100.00%
2     S2        5.00    50.00%
3     S3        0.00     0.00%

Student ID: S1
Start exam ID: E1
Error: student S1 has already attempted exam E1.
```

### 3.4 Git and collaboration

| Member | Ownership | Packages |
|---|---|---|
| Member 1 | Domain, question bank, factories, builder | `domain`, `factory`, `builder`, question service |
| Member 2 | Exam, attempt, evaluation, ranking | `service`, `strategy`, `observer`, `facade` |
| Member 3 | Persistence, CLI, exceptions, integration | `repository`, `ui`, `exception`, `util` |

- `main` stays runnable. Work happens on short-lived `feature/<area>-<topic>` branches.
- Every change goes through a pull request reviewed by one other member.
- Commit messages are imperative and scoped, for example `evaluation: apply penalty only to answered questions`.
- Each member commits their own work and can explain it in the demo.
- Release:

```bash
git tag -a v1.0 -m "P07 final submission"
git push origin v1.0
```

#### Schedule to submission

| Dates | Milestone |
|---|---|
| 21–22 Dec | Agree interfaces, domain classes and file formats |
| 23–25 Dec | Parallel implementation of the three areas |
| 26 Dec | First end-to-end integration |
| 27 Dec | Seed data, tests, edge cases |
| 28 Dec | Diagrams, README, transcripts; feature freeze |
| 29 Dec | Fresh-clone test on a second machine, fixes |
| 30 Dec | Tag `v1.0` and submit |
| 31 Dec – 4 Jan | Demo rehearsals |

### 3.5 Presentation and demo

**Slides:** problem → features → architecture → patterns and SOLID → demo → testing → team contributions → Phase 2.

**Demo script (about 8 minutes):**

| Time | Step | Rubric evidence |
|---|---|---|
| 0:00 | Fresh clone and launch with seed data | Documentation |
| 1:00 | Add one question of a chosen type | Functionality |
| 2:00 | Build and publish an exam with negative marking | Functionality |
| 3:00 | Student S4 attempts, with one wrong and one blank answer | Functionality |
| 4:30 | Show score and rank list | Functionality |
| 5:00 | S4 retries and is refused; enter invalid input | Edge cases |
| 6:00 | Walk through `GradingStrategy`, `Question`, `Repository` | Code Quality |
| 7:00 | Show bonus features that are complete | Innovation |

Keep a tagged, tested copy and a clean data folder ready as a fallback.

---

## 4. Technologies Used

| Layer | Technology | Phase | Use | Why it fits the constraints |
|---|---|---|---|---|
| Language | Java 17+ | 1 | All core code | Course language, long-term support release |
| Value types | Records | 1 | `ExamItem`, `AttemptKey`, `Result`, views | Concise immutable data with `equals` and `hashCode` |
| Closed hierarchies | Sealed interfaces | 1 | `ExamEvent` | Fixed set of event types |
| Type checks | Pattern matching for `instanceof` | 1 | Event listeners | Avoids casts |
| Data processing | Streams, lambdas | 1 | Filtering, ranking, analytics | Built in |
| Absence handling | `Optional` | 1 | Repository lookups | Makes "not found" explicit |
| Time | `java.time` (`Instant`, `Duration`, `Clock`) | 1 | Deadlines | Injected `Clock` makes expiry testable |
| Arithmetic | `BigDecimal` | 1 | Marks and penalties | Exact decimal results |
| Collections | `java.util` | 1 | See Section 5.6 | Mandatory requirement |
| File I/O | `java.nio.file` | 1 | Persistence | Portable paths, no database setup |
| Concurrency | `java.util.concurrent` | 1–2 | Atomic key set now, timer later | No third-party scheduler |
| IDE | Eclipse | 1 | Development | Specified for the project |
| Version control | Git, GitHub | 1–2 | Pull requests, tags | Traceable team contribution |
| Backend | `jdk.httpserver` | 2 | REST-style endpoints | Ships with standard JDKs |
| Frontend | HTML, CSS, JavaScript | 2 | Browser interface | No build tool needed |

Notes:

- Pattern matching for `switch` and record patterns are not final in Java 17, so they are not used.
- `jdk.httpserver` has no built-in JSON support. Phase 2 needs either a small hand-written JSON layer or an approved library.
- Zero external libraries means a fresh clone needs only a JDK, which makes building and grading simple.

---

## 5. Architecture

### 5.1 Layered architecture

```mermaid
flowchart TD
    UI["ui: Console CLI"] --> FAC["facade: ExamManagementFacade"]
    API["Phase 2: HTTP adapter"] -.-> FAC
    FAC --> SVC["service: business rules"]
    SVC --> DOM["domain: entities and value objects"]
    SVC --> PAT["factory, builder, strategy, observer"]
    PAT --> DOM
    SVC --> REPI["repository: interfaces"]
    REPF["repository.file: implementations"] --> REPI
    REPF --> DISK[("data/*.txt")]
```

**Dependency rules**

- `ui` imports the facade interfaces, view records and exceptions. It never imports repositories.
- `domain` depends on no service, UI or persistence class.
- Services depend on repository **interfaces**.
- Only `ui.Main` (the composition root) creates concrete implementations.
- Exceptions are a shared package used by all layers, not a bottom layer.

### 5.2 Package and file tree

```text
P07-ExamSystem/
├── src/com/bytecoders/exam/
│   ├── domain/
│   │   ├── Question.java                 # abstract: id, text, topic, options, key
│   │   ├── SingleChoiceQuestion.java     # exactly one correct option
│   │   ├── MultipleChoiceQuestion.java   # one or more correct options
│   │   ├── TrueFalseQuestion.java        # fixed True/False options
│   │   ├── QuestionType.java             # enum
│   │   ├── Exam.java                     # title, items, duration, policy, status
│   │   ├── ExamItem.java                 # record(questionId, marks)
│   │   ├── ExamStatus.java               # enum DRAFT, PUBLISHED
│   │   ├── GradingPolicy.java            # record(name, penaltyFraction)
│   │   ├── Attempt.java                  # state, deadline, responses
│   │   ├── AttemptKey.java               # record(studentId, examId)
│   │   ├── AttemptStatus.java            # enum
│   │   ├── Result.java                   # record: score, max, percentage
│   │   └── Student.java                  # record(id, name)
│   ├── factory/
│   │   ├── QuestionData.java             # record of raw creation input
│   │   ├── QuestionFactory.java          # abstract creator
│   │   ├── SingleChoiceQuestionFactory.java
│   │   ├── MultipleChoiceQuestionFactory.java
│   │   ├── TrueFalseQuestionFactory.java
│   │   └── QuestionFactoryRegistry.java  # Map<QuestionType, QuestionFactory>
│   ├── builder/
│   │   └── ExamBuilder.java              # validated exam construction
│   ├── strategy/
│   │   ├── GradingStrategy.java          # interface
│   │   ├── StandardGradingStrategy.java
│   │   ├── NegativeMarkingGradingStrategy.java
│   │   └── GradingStrategyResolver.java  # policy -> strategy
│   ├── observer/
│   │   ├── ExamEvent.java                # sealed interface with record subtypes
│   │   ├── ExamEventListener.java        # interface
│   │   ├── ExamEventPublisher.java       # register and publish
│   │   └── AuditLogListener.java         # writes audit.log
│   ├── service/
│   │   ├── QuestionBankService.java      # question CRUD and locking
│   │   ├── ExamService.java              # create, publish, look up
│   │   ├── AttemptService.java           # start, save, submit, duplicates
│   │   ├── EvaluationService.java        # drains queue, stores results
│   │   └── RankingService.java           # rank list
│   ├── facade/
│   │   ├── FacultyOperations.java        # interface
│   │   ├── StudentOperations.java        # interface
│   │   ├── ResultOperations.java         # interface
│   │   ├── ExamManagementFacade.java     # implements all three
│   │   ├── QuestionView.java             # record without answer key
│   │   ├── AttemptView.java              # record
│   │   └── RankEntry.java                # record(rank, studentId, score, pct)
│   ├── repository/
│   │   ├── Repository.java               # Repository<T, ID>
│   │   └── file/
│   │       ├── AbstractFileRepository.java
│   │       ├── QuestionFileRepository.java
│   │       ├── ExamFileRepository.java
│   │       ├── AttemptFileRepository.java
│   │       └── ResultFileRepository.java
│   ├── exception/
│   │   ├── ExamException.java            # checked base
│   │   ├── DuplicateAttemptException.java
│   │   ├── ExamNotFoundException.java
│   │   ├── TimeExpiredException.java
│   │   ├── InvalidQuestionException.java
│   │   ├── InvalidExamException.java
│   │   └── PersistenceException.java
│   ├── util/
│   │   ├── LineCodec.java                # escape, split, join
│   │   ├── AppConfig.java                # enum singleton
│   │   └── IdGenerator.java              # UUID-based IDs
│   └── ui/
│       ├── Main.java                     # composition root
│       ├── FacultyMenu.java
│       ├── StudentMenu.java
│       └── ConsoleInput.java             # validated input
├── test/com/bytecoders/exam/TestRunner.java
├── data/seed/
├── docs/
├── README.md
└── PROJECT_OVERVIEW.md
```

Add `src` and `test` as Eclipse source folders. Phase 2 adds `analytics`, `auth`, `web` and a `ShuffleService`.

### 5.3 UML class diagram (core)

```mermaid
classDiagram
    class Question {
        <<abstract>>
        -String id
        -String text
        -List~String~ options
        -Set~Integer~ correctOptions
        +isCorrect(Set~Integer~) boolean
        +type()* QuestionType
        +maxSelections()* int
    }
    Question <|-- SingleChoiceQuestion
    Question <|-- MultipleChoiceQuestion
    Question <|-- TrueFalseQuestion

    class Exam {
        -String id
        -List~ExamItem~ items
        -Duration duration
        -GradingPolicy policy
        -ExamStatus status
        +publish()
    }
    Exam *-- ExamItem
    Exam *-- GradingPolicy
    ExamItem ..> Question : references by ID

    class Attempt {
        -AttemptKey key
        -Map responses
        -Instant deadline
        -AttemptStatus status
        +recordAnswer(questionId, selected, now)
        +submit(now)
    }
    Attempt *-- AttemptKey
    Attempt ..> Exam

    class GradingStrategy {
        <<interface>>
        +score(Question, Set~Integer~, BigDecimal) BigDecimal
    }
    GradingStrategy <|.. StandardGradingStrategy
    GradingStrategy <|.. NegativeMarkingGradingStrategy

    class Repository~T~ {
        <<interface>>
        +save(T)
        +findById(id) Optional~T~
        +findAll() List~T~
        +deleteById(id)
    }
    class AbstractFileRepository~T~ {
        <<abstract>>
    }
    Repository <|.. AbstractFileRepository
    AbstractFileRepository <|-- QuestionFileRepository
    AbstractFileRepository <|-- ExamFileRepository
    AbstractFileRepository <|-- AttemptFileRepository
    AbstractFileRepository <|-- ResultFileRepository

    EvaluationService ..> GradingStrategy
    EvaluationService ..> Result
```

#### Package diagram

```mermaid
flowchart LR
    ui --> facade
    facade --> service
    service --> factory
    service --> builder
    service --> strategy
    service --> observer
    service --> repository
    service --> domain
    factory --> domain
    builder --> domain
    strategy --> domain
    repository --> domain
    file["repository.file"] --> repository
    file --> util
```

### 5.4 Key contracts

```java
public abstract class Question {
    private final String id;
    private final String text;
    private final String topic;
    private final List<String> options;
    private final Set<Integer> correctOptions;

    protected Question(String id, String text, String topic,
                       List<String> options, Set<Integer> correctOptions) {
        if (text == null || text.isBlank()) {
            throw new InvalidQuestionException("Question text is required");
        }
        if (options.size() < 2 || correctOptions.isEmpty()
                || correctOptions.stream().anyMatch(i -> i < 0 || i >= options.size())) {
            throw new InvalidQuestionException("Invalid options or answer key");
        }
        this.id = id;
        this.text = text;
        this.topic = topic;
        this.options = List.copyOf(options);
        this.correctOptions = Set.copyOf(correctOptions);
    }

    public final boolean isCorrect(Set<Integer> selected) {
        return correctOptions.equals(selected);
    }

    public abstract QuestionType type();
    public abstract int maxSelections();
    // getters omitted
}
```

```java
public interface GradingStrategy {
    BigDecimal score(Question question, Set<Integer> selected, BigDecimal marks);
}

public final class NegativeMarkingGradingStrategy implements GradingStrategy {
    private final BigDecimal penaltyFraction;

    public NegativeMarkingGradingStrategy(BigDecimal penaltyFraction) {
        this.penaltyFraction = penaltyFraction;
    }

    @Override
    public BigDecimal score(Question q, Set<Integer> selected, BigDecimal marks) {
        if (selected.isEmpty()) return BigDecimal.ZERO;
        return q.isCorrect(selected) ? marks : marks.multiply(penaltyFraction).negate();
    }
}
```

```java
public interface Repository<T, ID> {
    void save(T entity);              // insert or replace
    Optional<T> findById(ID id);
    List<T> findAll();
    void deleteById(ID id);
}

public interface StudentOperations {
    List<String> availableExamIds(String studentId);
    AttemptView startOrResume(String studentId, String examId) throws ExamException;
    void saveAnswer(String attemptId, String questionId, Set<Integer> selected)
            throws ExamException;
    Result submit(String attemptId) throws ExamException;
}
```

Duplicate prevention in `AttemptService`:

```java
// Rebuilt from the attempt repository at startup
private final Set<AttemptKey> usedKeys = ConcurrentHashMap.newKeySet();

// Inside startOrResume:
AttemptKey key = new AttemptKey(studentId, examId);
if (!usedKeys.add(key)) {
    return findInProgress(key)
            .orElseThrow(() -> new DuplicateAttemptException(key));
}
// create and persist the attempt; remove the key if persisting fails
```

`startOrResume` is `synchronized`, so a concurrent caller cannot see a reserved key before the attempt is stored.

### 5.5 OOP hierarchy and custom exceptions

| OOP concept | Example |
|---|---|
| Inheritance | `SingleChoiceQuestion extends Question` |
| Abstraction | `Question`, `QuestionFactory`, `AbstractFileRepository` |
| Interface | `GradingStrategy`, `Repository`, `ExamEventListener` |
| Polymorphism | `maxSelections()`, `GradingStrategy.score()` |
| Encapsulation | `Attempt` changes state only through its own methods |
| Composition | `Exam` contains `ExamItem` values |

| Exception | Kind | Raised when | Handling |
|---|---|---|---|
| `ExamException` | Checked base | Recoverable business failure | UI shows the message |
| `DuplicateAttemptException` | Checked | Exam already attempted | Return to menu |
| `ExamNotFoundException` | Checked | Unknown or unpublished exam ID | Re-prompt |
| `TimeExpiredException` | Checked | Action after deadline | Show submitted result |
| `InvalidQuestionException` | Unchecked | Question rules violated | Re-enter data |
| `InvalidExamException` | Unchecked | Builder validation fails | Re-enter data |
| `PersistenceException` | Unchecked | I/O failure or corrupt record | Report file and line, stop safely |

### 5.6 Collections usage

| Interface | Implementation | Location | Purpose |
|---|---|---|---|
| `List<String>` | `List.copyOf` | `Question.options` | Ordered options |
| `List<ExamItem>` | `ArrayList` | `Exam.items` | Ordered questions |
| `List<RankEntry>` | `ArrayList` | `RankingService` | Sorted rank list |
| `Set<Integer>` | `Set.copyOf` / `HashSet` | Keys and responses | Order-independent multi-select comparison |
| `Set<AttemptKey>` | `ConcurrentHashMap.newKeySet()` | `AttemptService` | One attempt per student per exam |
| `Map<ID, T>` | `LinkedHashMap` | `AbstractFileRepository` | Lookup by ID, stable file order |
| `Map<QuestionType, QuestionFactory>` | `EnumMap` | `QuestionFactoryRegistry` | Factory selection |
| `Map<String, Set<Integer>>` | `HashMap` | `Attempt.responses` | Answer per question |
| `Queue<String>` | `ArrayDeque` (Phase 1), `LinkedBlockingQueue` (Phase 2) | `EvaluationService` | Submitted attempt IDs awaiting marking, first in first out |

In Phase 1 the queue is drained immediately after each submission. At startup, any attempt still `SUBMITTED` is queued again.

### 5.7 Design patterns (GoF)

| Pattern | Classes | Problem solved | Why it fits P07 |
|---|---|---|---|
| Factory Method | `QuestionFactory` and three concrete factories | Create the correct question subtype | Three real product types with different rules |
| Builder (fluent variant) | `ExamBuilder` | Avoid long constructors and half-valid exams | Exams have many settings and a list of items |
| Strategy | `GradingStrategy` and implementations | Swap marking rules | Policy varies per exam |
| Template Method | `AbstractFileRepository.loadAll()` / `persist()` with `parse`, `format`, `idOf` hooks | Remove duplicated file handling | Same algorithm, four record formats |
| Observer | `ExamEventPublisher`, `ExamEventListener` | React to events without coupling | Audit log now, timer notifications later |
| Facade | `ExamManagementFacade` | One entry point over several services | Shared by CLI and future HTTP adapter |
| Singleton | `AppConfig` enum | One shared configuration | Read only in `Main`, then passed as values |

**Repository** is also used. It is an architectural (enterprise) pattern, not a GoF pattern, so it is not counted above. **Adapter** will arise naturally in Phase 2, when the HTTP layer adapts requests to facade calls.

**Intentionally not implemented**

| Patterns | Reason |
|---|---|
| Abstract Factory, Prototype | No product families or cloning requirement |
| Adapter (Phase 1), Bridge, Composite, Decorator | No incompatible interfaces, two-axis variation, tree structure or stacked behaviour |
| Flyweight, Proxy | No memory pressure or access surrogate needed |
| Chain of Responsibility, Command, Mediator | Direct service calls are clearer |
| Interpreter, Visitor | No grammar or stable object structure needing many operations |
| Iterator | Java's built-in iterators are used |
| Memento, State | No undo; the attempt states are simple enough for an enum |

### 5.8 SOLID mapping

| Principle | Concrete application | Violation avoided |
|---|---|---|
| **S** Single Responsibility | `AttemptService` manages attempts, `EvaluationService` marks, `RankingService` ranks | One manager class doing everything |
| **O** Open/Closed | A new `GradingStrategy` needs no change to the scoring loop; it is registered in `GradingStrategyResolver` | Growing conditionals in evaluation |
| **L** Liskov Substitution | Any `Question` subclass works in `Exam`, marking and views; none throws "unsupported" | Subtypes needing special cases |
| **I** Interface Segregation | `StudentMenu` sees only `StudentOperations` and `ResultOperations` | Student code able to call faculty methods |
| **D** Dependency Inversion | Services receive `Repository<T, ID>` and `Clock` through constructors | Services creating file classes directly |

Open/Closed applies to behaviour, not wiring: a new question type still needs a `QuestionType` value, a factory, a registry entry and a codec mapping.

### 5.9 Submission sequence

```mermaid
sequenceDiagram
    participant S as StudentMenu
    participant F as Facade
    participant A as AttemptService
    participant E as EvaluationService
    participant G as GradingStrategy
    participant R as Repositories

    S->>F: submit(attemptId)
    F->>A: submit(attemptId)
    A->>R: save attempt as SUBMITTED
    F->>E: enqueue(attemptId) and process
    E->>R: load attempt, exam, questions
    loop each ExamItem
        E->>G: score(question, selected, marks)
        G-->>E: item score
    end
    E->>R: save Result, mark EVALUATED
    E-->>F: Result
    F-->>S: score and percentage
```

### 5.10 Eclipse-first to full-stack migration

```text
Phase 1:  Console CLI ─────────────► Facade ─► Services ─► Domain ─► Files

Phase 2:  Browser ─► HTTP adapter ─► Auth ─► Facade ─► Services ─► Domain ─► Files or DB
```

The CLI's dependence on the facade allows a second client to reuse the business logic. That dependency alone does not guarantee an unchanged core. The goal of **no changes to domain, evaluation and pattern classes** also depends on these Phase 1 rules:

| Rule to follow now | What it protects |
|---|---|
| No `Scanner` or `System.out` outside `ui` | Services work over HTTP |
| Student ID is a method argument, never a global "current user" | Many users at once and authentication |
| Facade returns view records, never answer keys to students | Safe API responses |
| `Clock` is injected and submission is idempotent | Timer and manual submit cannot mark twice |
| Attempt changes are synchronized per operation | Concurrent requests |
| Repositories sit behind interfaces | Storage can be replaced |

Expected Phase 2 changes:

| Area | Change |
|---|---|
| New code | `web`, `auth`, `analytics`, timer and shuffle classes |
| Composition root | Wire new components |
| Facade | Add analytics operations and apply shuffled order to views |
| Repositories | Make file access thread-safe or replace the implementation |
| Domain and grading strategies | No change expected |

Before exposing the API beyond a local demo, derive the student ID from the authenticated session, verify that each attempt belongs to that student, and use HTTPS.
