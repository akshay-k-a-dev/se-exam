# SOFTWARE ENGINEERING PRINCIPLES - COMPREHENSIVE STUDY NOTES
## Calicut University | 5th Semester BSc CS/BCA | Exam Preparation

---

## TABLE OF CONTENTS
1. Software Engineering Fundamentals
2. SDLC & Software Process Models
3. Requirements Engineering
4. Software Design & UML
5. Coding & Implementation
6. Testing & Quality Assurance
7. Software Maintenance & Re-engineering
8. Predicted Exam Questions

---

# 1. SOFTWARE ENGINEERING FUNDAMENTALS

## Definition & Objectives

**Software Engineering** is an engineering branch associated with development of software products using well-defined scientific principles, methods, and procedures.

### Seven Core Objectives:
1. **Maintainability** - Software evolves to meet changing requirements
2. **Correctness** - Implements requirements specified in SRS document
3. **Reusability** - Modules can be reused to develop new products
4. **Testability** - Facilitates test criteria establishment and evaluation
5. **Reliability** - Program performs desired function over arbitrary time period
6. **Portability** - Software transfers between computer systems/environments
7. **Adaptability** - Accommodates differing system constraints and user needs

---

## Characteristics of Good Software

### Three Categories:

#### 1. OPERATIONAL (How software works)
- Budget compliance
- Usability
- Efficiency
- Correctness
- Functionality
- Dependability
- Security
- Safety

#### 2. TRANSITIONAL (Software movement between platforms)
- Portability
- Interoperability
- Reusability
- Adaptability

#### 3. MAINTENANCE (Software longevity)
- Modularity
- Maintainability
- Flexibility
- Scalability

---

## Classification of Software

1. **System Software** - OS, compilers, utilities
2. **Real-time Software** - Embedded systems, control systems
3. **Business Software** - Payroll, inventory, banking
4. **Engineering/Scientific Software** - CAD, simulations
5. **Artificial Intelligence Software** - Expert systems, machine learning
6. **Web-Based Software** - E-commerce, SaaS applications
7. **Personal Computer Software** - Desktop applications

---

## Program vs Software

| Aspect | Program | Software |
|--------|---------|----------|
| **Definition** | Combination of source & object code | Program + Documentation + Procedures |
| **Scope** | Code focused | Complete system |
| **Completeness** | Partial product | Complete product |
| **Documentation** | Not mandatory | Essential |
| **Testing** | Often minimal | Comprehensive |

**Key Point:** Program is a subset of software. Software becomes complete only with documentation and operating procedure manuals.

---

## Software Myths - Critical Exam Topic

### MANAGEMENT MYTHS

**Myth 1:** Organization members can acquire all information from a manual containing standards, procedures, and principles.
- **Reality:** Standards are often incomplete, inadaptable, and outdated. Developers unaware of or don't follow all standards.

**Myth 2:** If project is behind schedule, adding programmers reduces the time gap.
- **Reality:** Adding manpower to behind-schedule projects further delays them. New workers need time to learn about the project.

**Myth 3:** Outsourcing software to third party allows management to relax.
- **Reality:** Outsourcing doesn't help incompetent management. Organization invariably suffers without internal project control.

### USER MYTHS

**Myth 1:** Brief initial requirements are enough; detailed requirements can be added later.
- **Reality:** Starting with incomplete, ambiguous requirements leads to software failure. Complete formal requirement description essential before development.

**Myth 2:** Software is flexible; requirement changes can be added during any phase.
- **Reality:** Changes early cost less than later phases. Late changes require redesigning and extra resources.

### DEVELOPER MYTHS

**Myth 1:** Software development is complete when code is delivered.
- **Reality:** 50-70% of efforts expended after software delivery. Documentation and configuration crucial for success.

**Myth 2:** Quality depends only on program quality.
- **Reality:** Success requires: program quality + documentation + software configuration + proper testing.

**Myth 3:** Software engineering requires unnecessary documentation that slows projects.
- **Reality:** Proper documentation enhances quality and reduces rework.

**Myth 4:** Quality can only be assessed after program execution.
- **Reality:** Quality measurable during any development phase using quality assurance mechanisms like Formal Technical Reviews (FTR).

---

# 2. SDLC & SOFTWARE PROCESS MODELS

## Software Process Framework

**Five Generic Framework Activities** (Core of all SDLC models):

### 1. COMMUNICATION
- Starts with customer-developer communication
- Requirements identification
- Project initiation

### 2. PLANNING
- Complete estimation
- Scheduling for project development
- Tracking and monitoring

### 3. MODELING
- Requirement analysis
- System design
- Algorithm development
- Flowchart creation
- Data modeling

### 4. CONSTRUCTION
- Code generation and implementation
- Unit testing
- Bug verification
- Ensures flow correctness and desired output

### 5. DEPLOYMENT
- Product delivery to customer
- Customer feedback collection
- Corrections and enhancements
- Quality improvements

---

## Umbrella Activities (Run throughout all SDLC phases)

1. **Risk Management** - Identify and mitigate project risks
2. **Software Quality Assurance (SQA)** - Quality monitoring and control
3. **Software Configuration Management (SCM)** - Version and change control
4. **Measurement** - Metrics and quantification
5. **Formal Technical Reviews (FTR)** - Design and code inspections

---

## SDLC Phases (7-Phase Model)

### Phase 1: Requirement Collection & Analysis ⭐
- **Who:** Senior team, stakeholders, domain experts
- **What:** Detailed requirements, quality planning, risk identification
- **Output:** Clear project scope, anticipated issues, opportunities

### Phase 2: Feasibility Study ⭐
- **Purpose:** Determine project viability
- **Five Types:**
  - **Economic:** Budget feasibility
  - **Legal:** Compliance with laws/regulations
  - **Operational:** Can required operations be created?
  - **Technical:** Current system support capability
  - **Schedule:** Completion timeline feasibility

### Phase 3: Design ⭐
- **High-Level Design (HLD):**
  - Module descriptions
  - Functionality outlines
  - Interface relationships
  - Database identification
  - Architecture diagrams

- **Low-Level Design (LLD):**
  - Functional logic of modules
  - Database details (type, size)
  - Complete interface specs
  - Dependency resolution
  - Error messages
  - Input/Output details

### Phase 4: Coding ⭐
- Code generation using chosen language
- Developer follows coding standards
- Uses tools: compilers, interpreters, debuggers
- Longest phase of SDLC

### Phase 5: Testing
- QA team tests entire system functionality
- Verifies software meets customer requirements
- Bug reporting and developer fixes
- Re-testing until bug-free

### Phase 6: Installation/Deployment
- Released after testing completion
- Deployment issue verification
- Final release to customers

### Phase 7: Maintenance
- **Bug Fixing:** Address unreported scenarios
- **Upgrade:** Update to newer versions
- **Enhancement:** Add new features
- Focus: Ensure needs continue met, system performs per specification

---

# 3. SOFTWARE LIFE CYCLE MODELS

## WATERFALL MODEL (Classical Linear Model) ⭐⭐⭐

### Characteristics:
- First SDLC model introduced
- Linear-sequential approach
- Each phase completed before next begins
- No phase overlapping
- Simple, rigid structure

### Five Phases:
1. Requirement Analysis
2. Design
3. Implementation
4. Testing
5. Maintenance

### Advantages:
✓ Simple and easy to understand
✓ Easy to manage due to rigidity
✓ Specific deliverables per phase
✓ Well-understood milestones
✓ Works for small projects with understood requirements
✓ Clear stages and well-documented process

### Disadvantages:
✗ No working software until late lifecycle
✗ High risk and uncertainty
✗ Poor for complex/OO projects
✗ Unsuitable for long projects
✗ Cannot accommodate requirement changes
✗ Difficult progress measurement
✗ Not suitable for moderate-high requirement change risk

---

## ITERATIVE MODEL ⭐⭐

### Characteristics:
- Same phases as Waterfall with fewer restrictions
- Phases conducted in multiple cycles
- Design modifications at each iteration
- New functional capabilities added repeatedly

### Process:
- Repeated cycles (iterative)
- Smaller portions at a time (incremental)
- Working model available early in development
- Issues identified and corrected early with limited budget

### Advantages:
✓ Working model available early
✓ Easy identification of design flaws
✓ Early corrective measures possible
✓ Cost-effective fixes

### Disadvantages:
✗ Applicable only to large, bulky projects
✗ Hard to break small systems into serviceable increments

---

## SPIRAL MODEL ⭐⭐⭐

### Characteristics:
- **Combines:** Iterative development + Waterfall's systematic control
- **Emphasis:** Risk analysis (Very High)
- Allows incremental releases
- Incremental refinement through iterations

### Structure:
- Goes around spiral based on risk
- Customer evaluation triggers next iteration
- Linear approach implements customer feedback

### Four Quadrants:
1. **Objective Setting** - Define objectives, risks, constraints
2. **Risk Analysis** - Analyze alternatives and risks
3. **Implementation** - Develop and test
4. **Evaluation** - Review and plan next iteration

### Advantages:
✓ Accommodates changing requirements
✓ Extensive prototype usage
✓ Accurate requirement capture
✓ Users see system early
✓ Better risk management (risky parts developed first)
✓ Smaller development portions

### Disadvantages:
✗ Complex management
✗ Project end unknown early
✗ Not suitable for small/low-risk projects
✗ Can be expensive for small projects
✗ Complex process
✗ Spiral may continue indefinitely

---

## INCREMENTAL PROCESS MODEL ⭐

### Characteristics:
- Requirements divided into stand-alone modules
- Each module: requirement → design → development → implementation → testing
- Subsequent releases add features to previous

### Process:
- Continuous until complete software achieved
- Modular increment approach

### Advantages:
✓ Easy error detection
✓ Easy testing and debugging
✓ Flexible development
✓ Risk managed through iteration
✓ Significant functionality to users early

### Disadvantages:
✗ Requires good planning
✗ High total cost
✗ Well-defined module interfaces required

---

## EVOLUTIONARY MODEL ⭐

### Characteristics:
- Combination of Iterative + Incremental models
- Cyclical development approach

### Four Phases:

1. **Requirement Definition** - Thorough analysis for initial specifications
2. **Model Construction** - Design, coding, testing
3. **User Evaluation** - Check satisfaction and completion
4. **Iteration** - Refine model based on feedback

### Advantages:
✓ Users experiment with partially developed systems
✓ Reduces errors through thorough core module testing
✓ Early problem detection

---

## V-MODEL (Verification & Validation Model) ⭐

### Characteristics:
- Each SDLC phase completed before next begins
- Verification (left side) matches Validation (right side)

### Verification Phases (Left Side):
- Business Requirement Analysis
- System Design
- Architecture Design
- Module Design

### Validation Phases (Right Side):
- Unit Testing
- Integration Testing
- System Testing
- Acceptance Testing

### Advantages:
✓ Highly disciplined
✓ Steps completed once
✓ Works for small projects with understood requirements
✓ Easy to understand and use
✓ Easy to manage

### Disadvantages:
✗ High risk and uncertainty
✗ Poor for complex/OO projects
✗ Poor for long projects
✗ Cannot accommodate requirement changes
✗ Difficult to go back and change functionality in testing stage
✗ No working software until late lifecycle

---

## PROTOTYPING MODEL ⭐

### Characteristics:
- Used when customers don't know exact requirements
- Prototype developed, tested, refined per feedback
- Prototype becomes basis for final product

### Six Steps:

1. **Requirement Gathering & Analysis**
2. **Quick Design**
3. **Build Prototype**
4. **Assessment/User Evaluation**
5. **Prototype Refinement**
6. **Engineer Product**

### Advantages:
✓ Reduces incorrect user requirement risk
✓ Good for changing/uncommitted requirements
✓ Regular visible process aids management
✓ Supports early product marketing
✓ Reduces maintenance cost
✓ Early error detection

---

## RAD MODEL (Rapid Application Development) ⭐

### Characteristics:
- Based on prototyping and iterative development
- No specific planning involved
- Planning integral to software writing

### Phases:
1. Planning
2. Analysis
3. Prototype
4. Repeat Analysis & Prototyping as necessary
5. Conclusion of Prototyping
6. Implementation

### Advantages:
✓ Accommodates changing requirements
✓ Progress measurable
✓ Short iteration times with powerful RAD tools
✓ Fewer people needed, quick productivity
✓ Reduced development time
✓ Increases component reusability
✓ Quick initial reviews
✓ Encourages customer feedback
✓ Early integration solves issues

---

## AGILE MODEL ⭐⭐⭐

### Definition:
"Agile" means swift or versatile. Agile process model = iterative development approach breaking tasks into smaller iterations without long-term planning. Project scope/requirements laid at beginning; iteration plans defined clearly.

### Phases:
1. Requirements gathering
2. Design the requirements
3. Construction/iteration
4. Testing/Quality assurance
5. Deployment
6. Feedback

### Agile Testing Methods:

#### SCRUM ⭐
- Agile development focused on team-based task management
- **Three Roles:**
  - **Scrum Master:** Sets up team, arranges meetings, removes obstacles
  - **Product Owner:** Creates product backlog, prioritizes delays, distributes functionality
  - **Scrum Team:** Manages its own work, completes sprint cycles

#### EXTREME PROGRAMMING (XP)
- Used when customer requirements constantly change
- Uncertainty about system performance

#### CRYSTAL
- **Three Concepts:**
  1. Chartering (team making, feasibility, planning)
  2. Cyclic Delivery (release plan updates, integrated product delivery)
  3. Wrap-up (deployment, post-deployment)

#### DSDM (Dynamic Software Development Method)
- Rapid application development strategy
- **Key Features:** Active user involvement, team decision authority
- **Techniques:** Time boxing, MoSCoW Rules, Prototyping
- **Seven Stages:** Pre-project, Feasibility, Business study, Functional iteration, Design/build iteration, Implementation, Post-project

#### FDD (Feature Driven Development)
- Focuses on "Designing and Building" features
- Small, separate work steps per function

#### LEAN SOFTWARE DEVELOPMENT
- Follows "just-in-time production" principle
- **Seven Phases:**
  1. Eliminating Waste
  2. Amplifying learning
  3. Defer commitment
  4. Early delivery
  5. Empowering team
  6. Building Integrity
  7. Optimize the whole

### When to Use Agile:
✓ Frequent changes required
✓ Highly qualified, experienced team available
✓ Customer available for continuous meetings
✓ Small project size

### Advantages:
✓ Frequent delivery
✓ Face-to-face communication with clients
✓ Efficient design meeting business requirements
✓ Anytime requirement changes acceptable
✓ Reduced total development time

### Disadvantages:
✗ Insufficient formal documentation creates confusion
✗ Crucial decisions may be misinterpreted later
✗ Maintenance difficult without documentation after team reassignment

---

# 4. REQUIREMENTS ENGINEERING

## Software Requirements - Three Types ⭐

### 1. FUNCTIONAL REQUIREMENTS ⭐
- **What:** End-user demanded basic system facilities
- **Characteristics:** Specific input → operation → expected output
- **Representation:** Visible in final product
- **Example:** Doctor retrieving patient information in hospital management system

### 2. NON-FUNCTIONAL REQUIREMENTS ⭐
- **What:** Quality constraints system must satisfy
- **Characteristics:** Implicit/expected characteristics (users assume them)
- **Also Called:** Non-behavioral requirements

**NFR Categories:**
- Performance (response time, security, storage)
- Portability
- Reliability
- Scalability
- Security
- Maintainability
- Reusability
- Flexibility
- Operating constraints
- Lifecycle constraints
- Economic constraints

### 3. DOMAIN REQUIREMENTS ⭐
- Specific to particular project category/domain
- Required system functionalities for specific domain
- Identified from domain model, not user-specific
- **Example:** In academic software - accessing faculty lists, student records

---

## Requirement Engineering Process ⭐

### Definition:
Gathering software requirements from client, analyzing and documenting them. Goal: develop and maintain sophisticated 'System Requirements Specification' document.

### Four-Step Process:

#### Step 1: FEASIBILITY STUDY ⭐
**Purpose:** Determine if desired system is practically feasible

**Five Types:**

| Type | Question |
|------|----------|
| **Economic** | Can project complete within budget? |
| **Legal** | Can handle cyber laws/compliance frameworks? |
| **Operational** | Can create expected operations? |
| **Technical** | Can current system support software? |
| **Schedule** | Complete within given timeline? |

**Output:** Feasibility report with management recommendations

#### Step 2: REQUIREMENT GATHERING ⭐
- If feasibility positive, start gathering requirements
- Analysts communicate with client and end-users
- Understand software expectations and desired features

#### Step 3: SOFTWARE REQUIREMENT SPECIFICATION (SRS) ⭐
**Definition:** Document created by system analyst after requirement collection from stakeholders.

**SRS Defines:**
- Hardware interaction
- External interfaces
- Operation speed
- System response time
- Software portability
- Maintainability
- Recovery speed
- Security
- Quality
- Limitations

**SRS Characteristics:**
- User requirements in natural language
- Technical requirements in structured language
- Design descriptions in Pseudo code
- Forms and GUI screen prints
- Conditional/mathematical notations for DFDs

**Requirements Must Be:**
- Clear
- Correct
- Consistent
- Coherent
- Comprehensible
- Modifiable
- Verifiable
- Prioritized
- Unambiguous
- Traceable
- From credible source

#### Step 4: SOFTWARE REQUIREMENT VALIDATION ⭐
**Purpose:** Check requirements against conditions:
- Can be practically implemented?
- Valid and per functionality/domain?
- Any ambiguities?
- Complete?
- Can be demonstrated?

**Common Validation Errors:**
- Illegal solutions
- Impractical solutions
- Incorrect expert interpretation
- Ambiguous requirements
- Incomplete specifications

---

## Requirement Elicitation Process

### Three-Phase Process:

#### 1. REQUIREMENTS GATHERING
- Discuss with client and users
- Know expectations
- Understand feature requirements

#### 2. ORGANIZING REQUIREMENTS
- Prioritize by importance, urgency, convenience
- Arrange in order

#### 3. NEGOTIATION & DISCUSSION
- Handle ambiguous/conflicting requirements
- Negotiate with stakeholders
- Prioritize and compromise reasonably
- Remove ambiguity and conflicts
- Document formal/informal, functional/non-functional requirements

---

## Requirement Elicitation Techniques ⭐

**Definition:** Process to find out requirements by communicating with client, end-users, system users, and stakeholders.

### Eight Techniques:

#### 1. INTERVIEWS ⭐
**Types:**
- **Structured (Closed):** Information decided in advance, follows pattern
- **Non-structured (Open):** Flexible, less biased, discovered on-fly
- **Oral/Written** format
- **One-to-one:** Two persons
- **Group Interviews:** Multiple participants (uncovers missing requirements)

#### 2. SURVEYS
- Query stakeholders about expectations
- Expectation collection from multiple stakeholders

#### 3. QUESTIONNAIRES ⭐
- Pre-defined objective questions with options
- Handed to stakeholders
- Results collected and compiled
- **Shortcoming:** Unmentioned options may leave issues unattended

#### 4. TASK ANALYSIS
- Analyze operations for which new system required
- Study existing software (if available)
- Collect proposed system requirements

#### 5. DOMAIN ANALYSIS
- Identify software domain category
- Consult domain experts
- Analyze general and specific requirements

#### 6. BRAINSTORMING ⭐
- Informal debate among stakeholders
- Record all inputs
- Further requirements analysis

#### 7. PROTOTYPING
- Build user interface without detail functionality
- User interprets features
- If no client reference software, create prototype based on initial requirements
- Client provides feedback
- Feedback serves as requirements gathering input

#### 8. OBSERVATION ⭐
- Expert team visits client's workplace
- Observes existing system operation
- Observes workflow and problem handling
- Team draws conclusions for requirement formation

---

## Software System Analyst ⭐

### Definition:
Person analyzing proposed system requirements and ensuring proper, correct documentation.

### When Active:
- During Software Analysis Phase of SDLC
- Ensures developed software meets client requirements

### Key Responsibilities:
✓ Analyze and understand intended software requirements
✓ Understand project contribution to organization objectives
✓ Identify requirement sources
✓ Validate requirements
✓ Develop and implement requirement management plan
✓ Document business, technical, process, and product requirements
✓ Coordinate with clients to prioritize and remove ambiguity
✓ Finalize acceptance criteria with stakeholders

---

## Software Metrics & Measures ⭐

### Definition:
Process of quantifying and symbolizing various software attributes and aspects. Provide measures for software process and product aspects.

**Importance:** "You cannot control what you cannot measure." - Tom DeMarco

### Four Types:

#### 1. SIZE METRICS
- **LOC (Lines of Code):** Thousands of delivered source code lines (KLOC)
- **Function Point Count:** Measures functionality provided; defines functional aspect size

#### 2. COMPLEXITY METRICS
- **McCabe's Cyclomatic Complexity:** Quantifies independent path numbers
- **Graph Theory Concepts:** Uses control flow graphs
- Represents program/module complexity

#### 3. QUALITY METRICS
- Defects types, causes, consequences
- Severity intensity
- Implications
- Defects found during development
- Defects reported after customer installation

#### 4. PROCESS METRICS
- SDLC phase methods and tools
- Company standards
- Development performance

#### 5. RESOURCE METRICS
- Effort, time, resources used
- Represents resource measurement

---

# 5. SOFTWARE DESIGN & UML

## Design Process Introduction

### Purpose:
Generate model showing **firmness, delight, and commodity** (quality, user satisfaction, functionality)

### Iterative Nature:
- Requirements → blueprint for software building
- Progressive refinement through iterations

---

## Design Concepts ⭐⭐⭐

### NINE FUNDAMENTAL CONCEPTS:

#### 1. ABSTRACTION ⭐
- Highest level solution stated in problem environment language
- Lower abstraction levels provide detailed descriptions
- **Procedural Abstraction:** Sequence with specific limited function
- **Data Abstraction:** Collection describing data object

#### 2. ARCHITECTURE
- **Definition:** Complete software structure
- Provides conceptual integrity
- Program module structure interaction
- Data structure components
- Detailed design activities from framework

#### 3. PATTERNS ⭐
- Design structure solving particular design problems
- Specified context solution

#### 4. MODULARITY ⭐
- Software separately divided into named, addressable components
- Sometimes called modules
- Integrate to satisfy problem requirements
- **Single attribute:** Permits easy program management

#### 5. INFORMATION HIDING ⭐
- Modules specified/designed so algorithm and data presentation not accessible to non-requiring modules
- Encapsulation principle

#### 6. FUNCTIONAL INDEPENDENCE ⭐
- **Definition:** Separation concept related to modularity, abstraction, information hiding
- **Accessed Using:** Two criteria:
  - **Cohesion:** Module performs single task, small interaction with other components
  - **Coupling:** Interconnection indication between modules

##### COHESION ⭐
- Information hiding concept extension
- Cohesive module: single task, small other-component interaction
- Desirable: high cohesion

##### COUPLING ⭐
- Interconnection between software structure modules
- Desirable: low coupling
- High coupling: difficult implementation, testing, maintenance

#### 7. REFINEMENT ⭐
- **Type:** Top-down design approach
- **Nature:** Elaboration process
- **Process:** Stepwise function statement decomposition until programming language statements reached
- **Result:** Hierarchy establishment

#### 8. REFACTORING
- Reorganization technique simplifying component design without changing function behavior
- Improves internal structure while maintaining external behavior

#### 9. DESIGN CLASSES ⭐
- Software model defined as design class set
- Each class: problem domain elements
- **Focus:** User-visible problem features

---

## Object-Oriented Design Concepts

### Characteristics:
- Popular design approach for analysis and design
- Languages using OO: C++, Java, .NET

### OO Concepts Used:
- Classes, objects, polymorphism, encapsulation
- Inheritance, dynamic binding, information hiding
- Interface, constructor, destructor

### Advantages:
✓ Improves software development
✓ Improves maintainability
✓ Faster, lower-cost development
✓ Creates high-quality software

### Disadvantages:
✗ Larger program size
✗ Not suitable for all program types

---

## Design Classes ⭐

### Definition:
Refined analysis classes providing design details.

### FIVE TYPES (By Architecture Layer):

#### 1. USER INTERFACE CLASSES
- **Purpose:** Human Computer Interaction (HCI)
- **Function:** Define HCI required abstractions

#### 2. BUSINESS DOMAIN CLASSES
- Common analysis class refinements
- **Include:** Required implementation attributes and methods
- Implement business domain elements

#### 3. PROCESS CLASSES
- Implement lower-level business abstractions
- Needed to completely manage business domain classes

#### 4. PERSISTENCE CLASSES
- Show data stores persisting behind software execution
- **Function:** Data retention and retrieval

#### 5. SYSTEM CLASSES
- Implement software management and control functions
- Allow operating and communicating in computing environment and outside world

---

## Design Class Characteristics ⭐

### Four Characteristics of Well-Formed Design Classes:

#### 1. COMPLETE & SUFFICIENT
- Total encapsulation of all required attributes and methods
- Nothing missing or extra

#### 2. PRIMITIVENESS
- Each method fulfills one service
- Single service not provided multiple ways
- Elementary nature

#### 3. HIGH COHESION ⭐
- Small, focused responsibility set
- Single-minded method and attribute application
- Strong internal connection

#### 4. LOW COUPLING ⭐
- Design class collaboration at minimum acceptable level
- Reduced interdependence
- High coupling: difficult implementation, testing, maintenance

---

## Software Design Model Elements

### FIVE TYPES:

#### 1. DATA DESIGN ELEMENTS
- High abstraction level data model production
- Progressive refinement to implementation-specific representation
- **Most Important:** Data structure
- Computer system processing

#### 2. ARCHITECTURAL DESIGN ELEMENTS
- Overall system view provision
- **Represented as:** Interconnected subsystem set
- **Derived from:** Requirement model analysis packages
- **Sources:**
  - Application domain information
  - Requirement model elements (DFD, analysis classes, relationships)
  - Architectural style and pattern per availability

#### 3. INTERFACE DESIGN ELEMENTS
- Information flow representation within and outside system
- Component communication
- **Important Elements:**
  1. User interface
  2. External interface (systems, networks)
  3. Internal interface (components)

#### 4. COMPONENT LEVEL DESIGN ELEMENTS
- **Analogy:** Detailed room specifications in house
- **Scope:** Internal details of each software component
- Data processing and structure occurrence
- Component operations interface
- **OO Context:** UML diagram representation
- UML: Processing logic representation

#### 5. DEPLOYMENT LEVEL DESIGN ELEMENTS
- Software functionality and subsystem physical computing environment allocation
- **Includes:** Personal computers, CPI servers, control panels

---

## Unified Modeling Language (UML) ⭐⭐⭐

### Definition:
General-purpose modeling language visualizing systems. Graphical language standardizing software industry for specifying, visualizing, constructing, documenting software system artifacts and business modeling.

### Benefits:
✓ Simplifies complex software design, implements OOP concepts
✓ Reduces extensive word explanations to few graphical diagrams
✓ Reduces time consumption for understanding
✓ Makes communication clear and real
✓ Acquires entire system in single view
✓ Eases programmer actual demand implementation with clear problem picture

### Types of UML: Structural & Behavioral

#### STRUCTURAL UML DIAGRAMS:
1. Class diagram ⭐
2. Package diagram
3. Object diagram
4. Component diagram
5. Composite structure diagram
6. Deployment diagram

#### BEHAVIORAL UML DIAGRAMS:
1. Activity diagram ⭐
2. Sequence diagram
3. Use case diagram ⭐
4. State diagram
5. Communication diagram
6. Interaction overview diagram
7. Timing diagram

---

## Use Case Diagrams ⭐⭐

### Type:
Dynamic/behavior diagram in UML

### Components:
- Actors
- Use cases
- Relationships

### Purpose:
- Capture particular system/subsystem functionality

### Uses:
✓ Gather system requirements
✓ Get outside system view
✓ Identify external/internal influencing factors
✓ Show requirement and actor interaction

### Elements to Identify:
- Functionalities represented as use cases
- Actors (human users, internal/external applications)
- Relationships and dependencies

### Guidelines for Efficient Diagrams:
✓ Choose important use case names identifying performed functionalities
✓ Give suitable actor names
✓ Show relationships and dependencies clearly
✓ Don't include all relationship types (main purpose: requirement identification)
✓ Use notes for important point clarification

### Uses:
- Requirement analysis and high-level design
- System context modeling
- Reverse engineering
- Forward engineering

---

## UML Class Diagrams ⭐⭐

### Definition:
Main object-oriented method building blocks. Show classes, relationships, interfaces, associations, collaborations.

### Main Purposes:
✓ Appropriately depict various OOP concept aspects
✓ Faster and efficient application design/analysis
✓ Base for deployment and component diagrams

### Syntax:
- **Rectangle:** Class representation with three subdivisions:
  - Name
  - Attributes
  - Operations
- **Visibility Modifiers:**
  - **+** = Public (everyone)
  - **#** = Protected (friends, derived)
  - **-** = Private (only me)

### Example Structure:
```
┌─────────────────────┐
│      ClassName      │ <- Name
├─────────────────────┤
│ - attribute: type   │ <- Attributes
│ + attribute: type   │
├─────────────────────┤
│ + operation()       │ <- Operations
│ # operation()       │
└─────────────────────┘
```

### Inheritance Representation:
- Parent class at top
- Child classes inherit properties
- Shown with lines and arrows

---

# 6. CODING & IMPLEMENTATION

## Coding Process & Goals ⭐

### Definition:
Process transforming system design into computer language format.

### Three Primary Goals:

#### 1. DESIGN TRANSFORMATION
- Transform system design to computer language format
- Executable by computer
- Performs tasks specified in design phase

#### 2. COST REDUCTION FOR LATER PHASES
- Testing cost reduction
- Maintenance cost reduction
- Efficient coding accomplishes this

#### 3. PROGRAM READABILITY ⭐
- Program easy to read and understand
- Increases code understanding and understandability
- Clear objective helps produce maintainable software

---

## Language Characteristics for Good Coding

### READABILITY ⭐
- High-level language allowing English-like program descriptions
- Self-documenting coding methods

### PORTABILITY ⭐
- High-level languages: machine-independent
- Portable software development facilitation

### GENERALITY ⭐
- Most languages: vast program collections possible
- Relieving diverse language expert requirement

### BREVITY ⭐
- Algorithm implementation with less code ability
- High-level programs: significantly shorter than low-level equivalents

### ERROR CHECKING ⭐
- Many programmer errors likely
- High-level languages: compile-time and run-time bug checking

### COST
- Language characteristic task
- Development effort and resource requirements

### QUICK TRANSLATION ⭐
- Fast translation permission

### EFFICIENCY ⭐
- Efficient object code creation authorization

### MODULARITY
- Separate compilation module development
- Self-consistency ensuring appropriate structure

### WIDELY AVAILABLE
- Language widespread availability
- Major machine and OS translator provision

---

## Coding Standards ⭐

**Definition:** Lists rules to follow during coding (variable naming, code layout, error conventions, etc.)

### Representative Standards:

#### 1. INDENTATION ⭐
- **Importance:** Proper, consistent indentation essential for readability
- **Used For:**
  - Control structure body emphasis (loops, selects)
  - Conditional statement body emphasis
  - New scope block emphasis

#### 2. INLINE COMMENTS ⭐
- Subroutine functioning analysis
- Algorithm key aspect analysis
- Frequent use

#### 3. GLOBAL VARIABLE USAGE RULES
- Allowed global data types definition
- Disallowed types specification

#### 4. STRUCTURED PROGRAMMING ⭐
- Structured/modular programming methods use
- **GOTO Statements:** NOT used (except in specific standards)
- **Reason:** "Spaghetti" code creation (hard to read/maintain)

#### 5. NAMING CONVENTIONS ⭐
**Example Convention:**
- Global variables: Capital letter beginning
- Local variables: Small letters
- Constants: Always capital letters

#### 6. ERROR HANDLING & EXCEPTION CONVENTIONS ⭐
- Error condition handling standardization
- Consistent function error condition return (0 or 1)
- Exception handling system standard

---

## Coding Guidelines ⭐

**Definition:** Best methods set for comfortable, maintainable program writing. (Most examples use C, applicable to all languages)

### Representative Guidelines:

#### 1. LINE LENGTH ⭐
- Keep source code lines at or below 80 characters
- **Reason:** Visibility on some terminals/tools; printer truncation above 80 columns

#### 2. SPACING ⭐
- Appropriate space use within code lines
- Improves readability

#### 3. CODE DOCUMENTATION ⭐
- **Thumb Rule:** Minimum one comment line per three source lines average
- Well-documented code essential

#### 4. FUNCTION LENGTH ⭐
- **Limit:** Not exceed 10 source lines
- **Reason:** Lengthy functions: difficult understanding, numerous bugs

#### 5. AVOID GOTO STATEMENTS ⭐
- GOTO use: unstructured, tough program understanding
- Reduces code quality

#### 6. INLINE COMMENTS ⭐
- Promote readability
- Explain complex logic

#### 7. ERROR MESSAGES ⭐
- Error handling: essential programming aspect
- Include necessary error testing logic
- **Important:** Meaningful error messages

---

# 7. TESTING & QUALITY ASSURANCE

## Software Testing Definition ⭐

Identifying software correctness by considering all attributes (Reliability, Scalability, Portability, Re-usability, Usability) and evaluating software component execution to find bugs, errors, or defects.

---

## Testing Types ⭐⭐⭐

### 1. UNIT TESTING ⭐
- **Focus:** Smallest software design unit
- **Scope:** Individual unit or interrelated unit groups
- **Usually Done By:** Programmer
- **Method:** Sample input, observe output
- **Purpose:** Verify individual component functionality

### 2. INTEGRATION TESTING ⭐
- **Purpose:** Combine unit-tested components into designed program structure
- **Definition:** Group component combination for output production testing

#### Four Integration Testing Types:

| Type | Description |
|------|-------------|
| **Top-Down** | Start with top modules, gradually integrate lower |
| **Bottom-Up** | Start with bottom modules, gradually integrate higher |
| **Sandwich** | Combine top-down and bottom-up |
| **Big-Bang** | All components integrated simultaneously |

### 3. REGRESSION TESTING ⭐
- **Trigger:** Every new module addition causes program changes
- **Purpose:** Ensure complete component proper functioning after additions
- **Coverage:** Whole component including new additions

### 4. ALPHA TESTING ⭐
- **Type:** Validation testing
- **When:** Before product release to customers
- **Usually Done By:** QA people
- **Characteristics:** Acceptance testing before customer release

### 5. BETA TESTING ⭐
- **Where:** One or more customer sites
- **Who:** Software end-users
- **Release:** Limited user numbers for real-time testing

### 6. SYSTEM TESTING
- **Purpose:** Different operating systems work fine verification
- **Type:** Black box testing
- **Focus:** Required input and output (not internal working)

---

## Manual Testing ⭐

### Definition:
Checking application functionality per customer needs without automation tools.

### Requirement:
- Proper product understanding (not specific tool knowledge)
- Easy test document preparation

### Three Manual Testing Types:

#### 1. WHITE BOX TESTING ⭐
- **Also Called:** Clear box, Open box, Transparent box, Code-based, Glass box testing
- **Definition:** Internal structure, design, coding testing to verify input-output flow and improve design, usability, security
- **Characteristics:** Code visible to testers
- **Focus:** Internal structure and code

**Advantages:**
✓ Code coverage verification
✓ Dead code identification
✓ Logic errors discovery

**Disadvantages:**
✗ Requires code knowledge
✗ Time-consuming
✗ Not user-perspective testing

#### 2. BLACK BOX TESTING ⭐
- **Also Called:** Behavioral testing
- **Definition:** Software application functionalities without internal code knowledge testing
- **Focus:** Input and output (not internal paths)
- **Based On:** Software requirements and specifications
- **Characteristics:** Internal code structure unknown
- **Approach:** Functionality-based

**Advantages:**
✓ User perspective
✓ No code knowledge required
✓ Easy to conduct
✓ Good for real-world scenarios

**Disadvantages:**
✗ Incomplete code coverage
✗ Limited bug identification
✗ Time-consuming

#### 3. GREY BOX TESTING (Gray Box) ⭐
- **Definition:** Combination of white box and black box testing
- **Characteristics:** Partial internal structure knowledge
- **Purpose:** Defects due to improper code structure or application use identification

**Characteristics:**
- White Box: Code structure known
- Black Box: Code structure unknown
- Grey Box: Code structure partially known

---

## Additional Testing Concepts ⭐

### SMOKE TESTING
- Initial testing after build
- Basic functionality verification
- "Build smoke testing" ensures basic features work

### VERIFICATION vs VALIDATION ⭐

| Aspect | Verification | Validation |
|--------|--------------|-----------|
| **Definition** | "Are we building the product right?" | "Are we building the right product?" |
| **Focus** | Process | Product |
| **Testing** | Internal/static | External/dynamic |
| **Scope** | Does design meet requirements | Does product meet user needs |
| **Activities** | Reviews, walkthroughs, inspections | Testing, user acceptance testing |

---

# 8. SOFTWARE MAINTENANCE & RE-ENGINEERING

## Software Maintenance Definition ⭐

Process of modifying software product after customer delivery. Primary purpose: modify and update software application after delivery to correct faults and improve performance.

---

## Maintenance Need ⭐

Software maintenance performed to:
✓ Correct faults
✓ Improve design
✓ Implement enhancements
✓ Interface with other systems
✓ Accommodate different hardware/software/system features/telecommunications

---

## Software Maintenance Categories ⭐⭐⭐

### Four Main Categories:

#### 1. CORRECTIVE MAINTENANCE ⭐
- **Purpose:** System use during bug rectification or system performance enhancement
- **When:** Bugs observed in use
- **Actions:** Faults fixed, performance improved

#### 2. ADAPTIVE MAINTENANCE ⭐
- **Purpose:** Product run on new platforms, operating systems, or interface with new hardware/software
- **Includes:** Modifications and updations
- **When:** Platform/OS/interface changes needed

#### 3. PERFECTIVE MAINTENANCE ⭐
- **Purpose:** Support new user features or change system functionalities per customer demands
- **Includes:** Feature additions, functionality changes
- **When:** User requests new capabilities

#### 4. PREVENTIVE MAINTENANCE ⭐
- **Purpose:** Future problem prevention
- **Includes:** Modifications preventing future issues
- **When:** Not currently significant but may cause serious future problems
- **Goal:** Attend problems before they become critical

---

## Software Re-Engineering ⭐

### Definition:
Updating software to current market standards without functionality impact. Thorough process where software design changed and programs rewritten.

### Need for Re-Engineering:
- Legacy software cannot keep pace with latest technology
- Hardware becoming obsolete, software updating difficult
- Functionality unchanged despite age
- **Example:** Unix originally in assembly → re-engineered in C (assembly difficult)
- Parts requiring more maintenance need re-engineering

---

## Re-Engineering Process ⭐

### Four-Step Process:

#### Step 1: DECIDE WHAT TO RE-ENGINEER
- Entire software or part?
- Identify re-engineering scope

#### Step 2: PERFORM REVERSE ENGINEERING
- Obtain existing software specifications
- System specification achievement through analysis/understanding

#### Step 3: RESTRUCTURE PROGRAM (If Required)
- **Example:** Function-oriented → Object-oriented programs
- Improve code structure

#### Step 4: RESTRUCTURE DATA
- Modify data structures as required

#### Step 5: APPLY FORWARD ENGINEERING
- Get re-engineered software
- Implement improvements

---

## Important Re-Engineering Terms

### REVERSE ENGINEERING ⭐
- **Definition:** System specification achievement through existing system analysis/understanding
- **Process:** Reverse SDLC model
- **Direction:** Higher abstraction level achievement by analyzing lower levels
- **Outcome:** Existing code → Design → System specification

### PROGRAM RESTRUCTURING ⭐
- **Definition:** Existing software re-structure and re-construction process
- **Scope:** Source code re-arranging (same or different programming language)
- **Types:** Source code-restructuring and/or data-restructuring
- **Impact on Functionality:** Not changed (reliability/maintainability enhanced)
- **Changes:** Component updates handling errors, obsolete platform dependency removal

### FORWARD ENGINEERING ⭐
- **Definition:** Desired software from hand-held specifications obtaining process
- **Assumption:** Previous software engineering already done
- **Distinction:** Always performed after reverse engineering
- **Process:** Same as software engineering process

---

# PREDICTED EXAM QUESTIONS

## 2-MARK QUESTIONS (Expected to Answer Best 10 out of 12)

### Frequently Asked Topics from Previous Year Papers:

1. **What is the first step in SDLC?**
   - Answer: Requirement collection and analysis

2. **Name three examples of Agile models.**
   - Answer: Scrum, Extreme Programming (XP), Crystal, DSDM, FDD, Lean

3. **List three types of software requirements.**
   - Answer: Functional, Non-functional, Domain requirements

4. **What is the first step of requirement elicitation?**
   - Answer: Requirements gathering (communicating with client and users)

5. **Define 'Object' in OO concepts.**
   - Answer: Instance of a class with attributes and behaviors

6. **What is the main purpose of a Use Case Diagram?**
   - Answer: Gather system requirements and model system context

7. **What is Coupling in software design?**
   - Answer: Indication of interconnection between modules in software structure

8. **List four types of software maintenance.**
   - Answer: Corrective, Adaptive, Perfective, Preventive

9. **What are umbrella activities in software process?**
   - Answer: Risk management, SQA, SCM, Measurement, FTR

10. **What is a Data Flow Diagram (DFD)?**
    - Answer: Graphical representation showing data flow through system processes

11. **Define Verification and Validation.**
    - Answer: Verification = "Building right product?", Validation = "Building right product?"

12. **What does DSDM stand for?**
    - Answer: Dynamic Software Development Method

13. **What is a System Analyst?**
    - Answer: Person analyzing proposed system requirements and ensuring proper documentation

14. **Explain the concept of Cohesion.**
    - Answer: Module performing single task with small interaction with other components

15. **What is Software re-engineering?**
    - Answer: Updating software to current standards without changing functionality

16. **How many phases are in traditional SDLC?**
    - Answer: Seven phases

17. **What is the simplest software development model?**
    - Answer: Waterfall Model

18. **Name two evolutionary process models.**
    - Answer: Iterative Model, Evolutionary Model, Incremental Model

---

## 5-MARK QUESTIONS (Expected to Answer Optimally 7)

### High-Priority Topics:

#### Question 1: Explain the Waterfall Model with Diagram
**Points to Cover:**
- Five phases (Requirement Analysis, Design, Implementation, Testing, Maintenance)
- Linear-sequential nature
- Each phase before next
- Advantages: Simple, easy management, clear deliverables
- Disadvantages: No working software until late, high risk, cannot accommodate changes
- Suitable for small projects with understood requirements

#### Question 2: Explain Agile Unified Process Activities
**Points to Cover:**
1. Requirements gathering
2. Design requirements
3. Construction/iteration
4. Testing/Quality assurance
5. Deployment
6. Feedback

#### Question 3: Explain Requirements Validation Errors
**Points to Cover:**
- Illegal solutions (violating standards/laws)
- Impractical solutions (implementation impossible)
- Incorrect interpretations by experts
- Ambiguous requirements
- Incomplete specifications
- Each error leads to cost increase

#### Question 4: Draw and Explain Activity Diagram with Example
**Points to Cover:**
- Purpose: Represent system behavior and workflow
- Components: Start, end, activities, decision points
- Example application (e.g., online purchase process)
- Flow representation from one activity to another

#### Question 5: Explain GOTO Statements in Structured Coding and Why Avoided
**Points to Cover:**
- GOTO statements create "spaghetti" code
- Hard to read and maintain
- Makes program flow difficult to follow
- Violates structured programming principles
- Better alternatives: loops, conditionals, functions
- Creates unpredictable program flow

#### Question 6: Explain Software Requirements Documentation (SRS)
**Points to Cover:**
- Definition: Formal document of all requirements
- Importance: Foundation for design and development
- Characteristics: Clear, correct, consistent, verifiable, unambiguous
- Components: Functional, non-functional, domain requirements
- SRS formats: Natural language, structured language, pseudo code, diagrams

#### Question 7: How Software Quality is Achieved
**Points to Cover:**
- Requirement understanding and analysis
- Proper design and review
- Code review and inspection
- Testing (unit, integration, system, UAT)
- Formal Technical Reviews (FTR)
- Quality assurance mechanisms applied at each phase
- Documentation quality
- Proper maintenance

#### Question 8: Explain Reverse vs Forward Engineering
**Points to Cover:**

**Reverse Engineering:**
- Obtaining system specification from existing code
- Going from low abstraction to high
- Understanding existing system
- Code → Design → Specification

**Forward Engineering:**
- Obtaining desired software from specifications
- Going from high abstraction to low
- Building new system
- Specification → Design → Code
- Performed after reverse engineering

#### Question 9: Explain Scrum Process
**Points to Cover:**
- Agile development process
- Three roles: Scrum Master, Product Owner, Scrum Team
- Sprint cycles (typically 2-4 weeks)
- Daily stand-ups
- Sprint planning and review
- Product backlog management
- Task management in team-based development

#### Question 10: Explain Software Process Framework Activity
**Points to Cover:**
- Five generic framework activities
- Communication: Customer-developer interaction
- Planning: Estimation, scheduling, tracking
- Modeling: Design, requirements analysis
- Construction: Coding, testing
- Deployment: Release, feedback

#### Question 11: Explain Requirements Negotiation and Validation
**Points to Cover:**
- Handle conflicting requirements from different stakeholders
- Prioritize requirements by importance/urgency
- Compromise unrealistic requirements reasonably
- Remove ambiguity through discussion
- Document final agreed requirements
- Validate feasibility before implementation

#### Question 12: Explain State Chart Diagram
**Points to Cover:**
- Purpose: Represent system state behavior
- Components: States, transitions, events, conditions
- Example: ATM system states
- Symbols: Circles/rectangles for states, arrows for transitions
- Use in object-oriented design

#### Question 13: Explain Design Model Elements (Any Two)
**Points to Cover:**
1. **Data Design:** High abstraction data models, refined to implementation
2. **Architectural Design:** Overall system structure, interconnected subsystems
3. **Interface Design:** Information flow representation, component communication
4. **Component Design:** Internal details of each software component
5. **Deployment Design:** Physical computing environment allocation

#### Question 14: Explain Concurrency Mechanism
**Points to Cover:**
- Managing simultaneous process execution
- Synchronization techniques
- Lock mechanisms
- Semaphores and monitors
- Deadlock prevention
- Race condition avoidance

#### Question 15: Difference Between Regression and Smoke Testing
**Points to Cover:**
- **Regression Testing:** Ensures whole system works after adding new modules
- **Smoke Testing:** Initial testing after build for basic functionality
- Scope difference
- Timing difference
- Purpose difference

#### Question 16: Explain Software Maintenance in Detail
**Points to Cover:**
- Definition and need
- Four categories: Corrective, Adaptive, Perfective, Preventive
- 50-70% effort after delivery
- Importance for system longevity
- Cost factors
- Maintenance strategies

---

## 10-MARK QUESTIONS (Answer Any One - No Ceiling)

### Recommended High-Probability Topics:

#### Question 1: Compare Specialized Process Models
**Points to Cover:**
- Waterfall Model (characteristics, phases, advantages, disadvantages)
- Spiral Model (risk analysis focus, phases, incremental releases)
- Agile Model (iterative, customer-focused, brief iterations)
- Incremental Model (module-by-module development)
- V-Model (verification-validation phases)
- Prototyping Model (customer feedback iterations)
- RAD Model (rapid prototyping and development)
- Comparisons in terms of: risk, time, customer involvement, flexibility, cost

#### Question 2: Explain Requirement Elicitation in Detail
**Points to Cover:**
- Definition and importance
- Eight elicitation techniques (Interviews, Surveys, Questionnaires, Task Analysis, Domain Analysis, Brainstorming, Prototyping, Observation)
- Each technique advantages and disadvantages
- When to use each technique
- Requirement elicitation process (Gathering → Organizing → Negotiation → Documentation)
- Common challenges
- Best practices

#### Question 3: Explain Fundamental Software Design Concepts
**Points to Cover:**
- Nine fundamental concepts: Abstraction, Architecture, Patterns, Modularity, Information Hiding, Functional Independence (Cohesion, Coupling), Refinement, Refactoring, Design Classes
- Each concept detailed explanation
- Real-world examples
- Relationships between concepts
- Importance in software development
- Design class characteristics: Complete/Sufficient, Primitiveness, High Cohesion, Low Coupling

#### Question 4: Explain Structured Coding Techniques in Detail
**Points to Cover:**
- Definition and importance
- Coding Standards: Indentation, Comments, Global variable rules, Structured programming, Naming conventions, Error handling
- Coding Guidelines: Line length, Spacing, Documentation, Function length, Avoid GOTO, Error messages
- Examples of each standard and guideline
- Benefits of following standards
- How standards improve code quality and maintainability

#### Question 5: Explain Garvin's Quality Dimensions
**Points to Cover:**
- Eight dimensions of software quality
- Performance (speed, efficiency)
- Features (functionality)
- Reliability (consistency)
- Conformance (standards adherence)
- Durability (lifetime)
- Serviceability (ease of maintenance)
- Aesthetics (design appeal)
- Perceived quality (reputation)
- Measurement and importance of each dimension
- How to achieve quality in all dimensions

#### Question 6: Explain Business Process Reengineering (BPR) and Software Re-engineering
**Points to Cover:**
- Definitions and differences
- Software re-engineering process
- Legacy software challenges
- When re-engineering needed
- Re-engineering steps: Decide scope, Reverse engineering, Program restructuring, Data restructuring, Forward engineering
- Reverse engineering details
- Forward engineering details
- Cost-benefit analysis
- Examples

#### Question 7: Comprehensive Software Development Process with Models
**Points to Cover:**
- Software development lifecycle phases (7 phases)
- SDLC process framework activities (5 activities)
- Umbrella activities (5 types)
- Different SDLC models comparison
- Waterfall, Spiral, Agile, Incremental, V-Model
- When each model appropriate
- Process metrics and quality assurance
- Tools and techniques
- Role of software engineer and stakeholders

#### Question 8: Explain Agile Model with Comprehensive Example
**Points to Cover:**
- Agile definition and characteristics
- Six phases of Agile
- Agile methodologies: Scrum, XP, Crystal, DSDM, FDD, Lean
- Each methodology details
- Comparison with traditional models
- Advantages and disadvantages
- When to use Agile
- Team composition
- Delivery cycles
- Real-world application example (e.g., web application development)
- Metrics and success factors

---

## QUESTION ANSWER TEMPLATES

### For 2-Mark Questions:
**Template:**
- Definition (1 line)
- Key points (2-3 points)
- Example if needed (optional)
- Total: 3-5 lines

### For 5-Mark Questions:
**Template:**
- Introduction/Definition
- Main components/steps (numbered or bullet points)
- Advantages/disadvantages or examples
- Conclusion
- Total: 1-1.5 pages

### For 10-Mark Questions:
**Template:**
- Introduction with context
- Detailed explanation of main concepts
- Comparison/examples if applicable
- Diagrams where relevant
- Advantages and disadvantages
- Real-world applications
- Conclusion
- Total: 3-4 pages (2000-2500 words)

---

## LAST-MINUTE REVISION CHECKLIST

### MUST KNOW (100% Certainty):
- [ ] Waterfall Model + Diagram
- [ ] Spiral Model + Risk Analysis
- [ ] Agile Model + Scrum
- [ ] SDLC 7 Phases
- [ ] Software Process Framework (5 activities)
- [ ] Umbrella Activities (5 types)
- [ ] Requirements Engineering Process (4 steps)
- [ ] Types of Requirements (3 types)
- [ ] Cohesion vs Coupling (definitions)
- [ ] Testing Types (Unit, Integration, System, Alpha, Beta)
- [ ] White Box vs Black Box Testing
- [ ] Software Maintenance 4 Types
- [ ] Reverse vs Forward Engineering
- [ ] Nine Design Concepts
- [ ] UML Diagrams (Use Case, Class)
- [ ] Design Classes (5 types)

### SHOULD KNOW (80% Certainty):
- [ ] Software Myths (3 categories)
- [ ] Feasibility Study (5 types)
- [ ] Requirement Elicitation Techniques (8 types)
- [ ] SRS Characteristics (10 characteristics)
- [ ] V-Model + Diagram
- [ ] Prototyping Model
- [ ] RAD Model
- [ ] Incremental Model
- [ ] Evolutionary Model
- [ ] Coding Standards (6 standards)
- [ ] Coding Guidelines (7 guidelines)
- [ ] Software Metrics (5 types)
- [ ] Design Model Elements (5 types)
- [ ] Re-engineering Process (5 steps)

### GOOD TO KNOW (60% Certainty):
- [ ] Software Classification (7 types)
- [ ] Software Characteristics (Operational, Transitional, Maintenance)
- [ ] OO Design Concepts
- [ ] System Analyst Role
- [ ] UI Requirements (10 requirements)
- [ ] Verification vs Validation
- [ ] Grey Box Testing
- [ ] Smoke Testing
- [ ] Regression Testing

---

## EXAM DAY STRATEGY

### Before Exam:
1. **Get proper sleep** the night before
2. **Have light breakfast** on exam day
3. **Arrive 15-20 minutes early**
4. **Bring multiple pens/pencils**
5. **Bring calculator** (if allowed)
6. **Review this checklist** before entering exam hall

### During Exam:

**For 2-Mark Questions:**
1. Read all 12 questions first
2. Mark easy questions
3. Answer marked questions first (best 10 will be counted)
4. Be concise: definition + 2-3 key points
5. Write legibly
6. Each answer: 3-5 lines maximum

**For 5-Mark Questions:**
1. Read all 7 questions first
2. Mark known topics
3. Answer all 7 questions (all count, optimal scoring required)
4. Each answer: 1-1.5 pages
5. Include: Definition → Explanation → Example/Advantage → Conclusion
6. Use diagrams where applicable

**For 10-Mark Questions:**
1. Choose ONE question (answer any one - choose your best)
2. Read both options completely
3. Choose the one you know better
4. No ceiling, write comprehensively
5. Include: Introduction → Detailed Explanation → Diagrams → Examples → Advantages/Disadvantages → Conclusion
6. Aim for 3-4 pages
7. Use clear diagrams (draw neatly)
8. Write structured answer with clear headers

### General Exam Hall Tips:
- Manage time: 2-marks (30 min) → 5-marks (50 min) → 10-marks (40 min)
- Write neatly - evaluators appreciate readability
- Use black/blue pen (not pencil for final answers)
- Diagrams should be clear and labeled
- Draw straight lines (use pencil ruler if needed)
- Don't waste time on questions you don't know
- Review answers if time permits

---

## IMPORTANT NOTES FOR QUICK REFERENCE

### Model Selection Criteria:
- **Waterfall:** Small projects, well-understood requirements, fixed scope
- **Spiral:** Large projects, high risk, changing requirements
- **Agile:** Small-medium teams, frequently changing requirements, customer collaboration
- **V-Model:** Critical systems, fixed requirements, high quality need
- **Prototyping:** Unclear requirements, customer needs feedback
- **RAD:** Tight deadlines, experienced team, component reusability

### Requirement Types Distinction:
- **Functional:** "What system does" (visible)
- **Non-Functional:** "How system performs" (implicit)
- **Domain:** "Specific to domain" (not user-specific)

### Quality Assurance Approaches:
- **Prevention:** Standards, Reviews, Planning
- **Detection:** Testing, Inspection
- **Correction:** Debugging, Maintenance

### Testing Priority:
1. **Unit Testing** (code level)
2. **Integration Testing** (modules together)
3. **System Testing** (whole system)
4. **UAT** (user acceptance)
5. **Regression Testing** (after changes)

---

## SUGGESTED STUDY SCHEDULE (If Exam Tomorrow)

### Tonight (7 PM - 11 PM):
- **7:00-8:00 PM:** Review Software Myths + Fundamentals
- **8:00-9:00 PM:** Review SDLC Models (Waterfall, Spiral, Agile)
- **9:00-10:00 PM:** Review Requirements Engineering + Testing
- **10:00-11:00 PM:** Review Design Concepts + UML

### Morning (6 AM - 9 AM):
- **6:00-6:30 AM:** Light breakfast, freshen up
- **6:30-7:30 AM:** Quick review checklist
- **7:30-8:30 AM:** Review Coding Standards + Maintenance
- **8:30-9:00 AM:** Quick mental review of model diagrams
- **9:00 AM:** Leave for exam center

---

END OF COMPREHENSIVE STUDY NOTES

**ALL THE BEST FOR YOUR EXAM! 🎓**

**Remember:** Understanding concepts is better than rote memorization. Focus on how things work rather than just definitions.

---

*Created: November 4, 2025 | For: Calicut University 5th Sem BSc CS/BCA | Paper: Software Engineering Principles*