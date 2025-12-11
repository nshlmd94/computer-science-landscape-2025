# The Complete Computer Science Landscape Map

**Purpose:** A comprehensive reference guide to understand what exists in Computer Science - organized by domain and by stack level.

**How to use this:** 
- Use the **Summary View** to see the big picture
- Use the **Domain View** to explore specific areas in depth
- Use the **Stack View** to understand how everything connects from hardware to applications
- Use the **Topic Index** to quickly find what something is about

---

## Table of Contents
1. [Summary View - The Big Picture](#summary-view)
2. [Domain View - Deep Dives](#domain-view)
3. [Stack View - How It All Connects](#stack-view)
4. [Topic Index - Quick Reference](#topic-index)

---

# Summary View - The Big Picture

## The Major Domains of Computer Science

### 1. **Theory & Mathematics**
*Understanding what's possible, what's hard, and why*
- **Core idea:** Mathematical foundations, what can/can't be computed, how hard problems are
- **Beginner:** Logic, proofs, discrete math, basic algorithms
- **Advanced:** Complexity theory, cryptography, formal verification
- **Why learn:** Understand limits of computation, design secure systems, prove correctness

### 2. **Systems**
*Building the infrastructure that makes everything else possible*
- **Core idea:** Operating systems, networks, databases, compilers - the "plumbing" of computing
- **Beginner:** How computers work, basic OS concepts, network basics
- **Advanced:** Distributed systems, OS internals, advanced databases, compiler design
- **Why learn:** Build scalable infrastructure, understand how software actually runs

### 3. **Software Engineering**
*Building reliable, maintainable software systems*
- **Core idea:** How to write good code, design systems, work in teams
- **Beginner:** Programming, testing, version control, basic design
- **Advanced:** Architecture patterns, large-scale system design, software processes
- **Why learn:** Build real products that work and can be maintained

### 4. **Artificial Intelligence & Machine Learning**
*Making computers learn and make decisions*
- **Core idea:** Systems that can learn from data, recognize patterns, make predictions
- **Beginner:** Basic ML algorithms, neural networks, training models
- **Advanced:** Deep learning, reinforcement learning, research-level AI
- **Why learn:** Build intelligent systems, automate decision-making, create AI products

### 5. **Hardware & Electronics**
*The physical machines that run all our software*
- **Core idea:** Circuits, processors, digital logic, embedded systems
- **Beginner:** Basic electronics, digital logic, microcontrollers
- **Advanced:** Computer architecture, VLSI design, embedded systems
- **Why learn:** Build robots, IoT devices, understand how computers physically work

### 6. **Human-Computer Interaction**
*Making technology usable by humans*
- **Core idea:** Designing interfaces, understanding users, making software intuitive
- **Beginner:** UI design principles, usability, prototyping
- **Advanced:** Accessibility, cognitive science applications, novel interfaces
- **Why learn:** Build products people actually want to use

### 7. **Graphics & Vision**
*Creating and understanding visual information*
- **Core idea:** Rendering images, computer vision, understanding visual data
- **Beginner:** Basic rendering, image processing, 2D graphics
- **Advanced:** Real-time rendering, computer vision, 3D reconstruction
- **Why learn:** Build games, visual effects, systems that "see"

### 8. **Security & Privacy**
*Protecting systems and data*
- **Core idea:** Cryptography, secure systems, threat models, privacy
- **Beginner:** Basic crypto, common vulnerabilities, secure coding
- **Advanced:** Advanced cryptography, security research, formal security
- **Why learn:** Build secure systems, understand attacks, protect privacy

### 9. **Specialized Applications**
*Applying CS to specific domains*
- **Core idea:** Computational biology, scientific computing, quantum computing, etc.
- **Varies by domain**
- **Why learn:** Apply computing to solve domain-specific problems

---

# Domain View - Deep Dives

## 1. Theory & Mathematics

### **What is this domain about?**
This is the "why" and "what's possible" of computer science. It's about understanding computation itself - what can be computed, how efficiently, and with what guarantees. It's the mathematical foundation everything else is built on.

### **Core Areas:**

#### **A. Discrete Mathematics & Logic**
*The mathematical language of computer science*

**Beginner Topics:**
- **Propositional and predicate logic** - How to reason formally about truth and falsehood
- **Sets, functions, relations** - The building blocks of mathematical reasoning
- **Proof techniques** - Direct proof, contradiction, induction
- **Counting and combinatorics** - How many ways can something happen?
- **Basic graph theory** - Nodes and edges, paths, trees
- **Modular arithmetic** - Clock math, used everywhere in CS

**Advanced Topics:**
- **Abstract algebra** - Groups, rings, fields (for cryptography)
- **Advanced graph theory** - Graph coloring, matching, flows
- **Formal logic systems** - Modal logic, temporal logic
- **Category theory** - Very abstract math for type systems and programming languages

**Why learn this:**
- Understand why algorithms work
- Reason about correctness
- Foundation for cryptography, algorithms, everything really
- Learn to think precisely and prove things

**What can you build with this:**
- Not directly building things - this is foundation for understanding
- But: secure systems (crypto), correct systems (formal verification), efficient systems (algorithm design)

---

#### **B. Algorithms & Data Structures**
*How to solve problems efficiently*

**Beginner Topics:**
- **Basic data structures:**
  - Arrays, linked lists - storing sequences
  - Stacks, queues - LIFO/FIFO structures
  - Hash tables - fast lookup
  - Trees (binary, BST) - hierarchical data
  - Heaps - priority queues
- **Basic algorithms:**
  - Searching (binary search)
  - Sorting (merge sort, quicksort, etc.)
  - Recursion and divide-and-conquer
- **Big O notation** - How fast/slow is this?
- **Basic problem-solving patterns**

**Intermediate Topics:**
- **Advanced data structures:**
  - Balanced trees (AVL, Red-Black)
  - Tries, suffix trees
  - Graphs (representations, traversals)
  - Union-Find / Disjoint sets
- **Graph algorithms:**
  - BFS, DFS - exploring graphs
  - Shortest paths (Dijkstra, Bellman-Ford)
  - Minimum spanning trees (Kruskal, Prim)
  - Topological sort
- **Dynamic programming** - Breaking problems into subproblems
- **Greedy algorithms** - Making locally optimal choices

**Advanced Topics:**
- **Advanced algorithms:**
  - Network flows and matching
  - String algorithms (KMP, Rabin-Karp)
  - Computational geometry
- **Amortized analysis** - Average cost over sequences
- **Randomized algorithms** - Using randomness for efficiency
- **Approximation algorithms** - Getting close when exact is too hard
- **Online algorithms** - Deciding without seeing the future

**Why learn this:**
- Write efficient code
- Solve complex problems systematically
- Pass technical interviews
- Foundation for everything else

**What can you build with this:**
- Any software that needs to be fast
- Search engines, recommendation systems
- Games, simulations
- Optimization tools

---

#### **C. Complexity Theory**
*Understanding how hard problems are*

**Beginner Topics:**
- **Time and space complexity** - How resources scale with input size
- **P vs NP informally** - Easy to solve vs easy to verify
- **Reduction concept** - Showing one problem is as hard as another

**Advanced Topics:**
- **Complexity classes:**
  - P - Polynomial time solvable
  - NP - Polynomial time verifiable
  - NP-Complete - The hardest problems in NP
  - NP-Hard - At least as hard as NP-Complete
  - PSPACE, EXPTIME, etc.
- **Reductions and hardness proofs**
- **Approximation complexity**
- **Randomized complexity classes**
- **Circuit complexity**
- **Interactive proofs, zero-knowledge proofs**

**Why learn this:**
- Know when a problem is fundamentally hard
- Understand why some things can't be done efficiently
- Foundation for cryptography (hardness assumptions)
- Avoid wasting time trying to solve provably hard problems optimally

**What can you build with this:**
- Make informed architectural decisions
- Design cryptographic systems
- Create approximation algorithms when exact is impossible

---

#### **D. Theory of Computation**
*What can and can't be computed?*

**Beginner Topics:**
- **Finite automata** - Simple state machines
- **Regular expressions and languages**
- **Context-free grammars** - Parsing languages
- **Turing machines** - Abstract model of computation
- **Church-Turing thesis** - What "computable" means

**Advanced Topics:**
- **Decidability** - Can this problem be solved algorithmically at all?
- **The halting problem** - Famous undecidable problem
- **Reducibility in computability**
- **Rice's theorem** - Limits of program analysis
- **Kolmogorov complexity** - Information content
- **Lambda calculus** - Functional programming foundation

**Why learn this:**
- Understand fundamental limits of computation
- Know what's impossible, not just hard
- Foundation for programming language theory
- Deep understanding of what computers can/can't do

**What can you build with this:**
- Design programming languages
- Build compilers and parsers
- Understand limits of program analysis and verification

---

#### **E. Mathematical Foundations for ML/AI**

**Linear Algebra**
*Math of vectors, matrices, transformations*

**Beginner Topics:**
- Vectors, vector operations
- Matrices, matrix multiplication
- Linear transformations
- Solving linear systems
- Eigenvalues and eigenvectors (basic)

**Advanced Topics:**
- Singular Value Decomposition (SVD)
- Matrix factorizations
- Tensor operations
- Numerical linear algebra
- Applications to dimensionality reduction

**Why learn this:**
- ESSENTIAL for machine learning
- Understanding neural networks
- Computer graphics
- Data analysis

---

**Probability & Statistics**
*Math of uncertainty and data*

**Beginner Topics:**
- Basic probability (events, conditional probability)
- Random variables (discrete, continuous)
- Expectation, variance
- Common distributions (uniform, binomial, normal, exponential)
- Basic statistics (mean, median, standard deviation)
- Hypothesis testing basics

**Advanced Topics:**
- Bayesian inference
- Markov chains, Markov processes
- Information theory (entropy, KL-divergence)
- Statistical learning theory
- Stochastic processes
- Monte Carlo methods

**Why learn this:**
- ESSENTIAL for machine learning
- Understanding uncertainty
- Data analysis and interpretation
- Probabilistic modeling

---

**Calculus & Optimization**
*Math of change and finding best solutions*

**Beginner Topics:**
- Derivatives (single and partial)
- Gradients
- Chain rule
- Optimization basics (finding minima/maxima)
- Gradient descent

**Advanced Topics:**
- Lagrange multipliers
- Convex optimization
- Numerical optimization methods
- Variational calculus
- Stochastic gradient descent and variants

**Why learn this:**
- ESSENTIAL for training ML models
- Understanding backpropagation
- Optimization in general
- Physics simulations

---

## 2. Systems

### **What is this domain about?**
Systems is about building the infrastructure that everything else runs on. It's the "plumbing" of computing - operating systems, networks, databases, the things that make it possible to run programs, communicate, and store data. Systems people care about performance, reliability, and scale.

### **Core Areas:**

#### **A. Computer Architecture**
*How computers are built and work at the hardware/software boundary*

**Beginner Topics:**
- **Digital logic** - Gates (AND, OR, NOT), Boolean algebra
- **Combinational circuits** - Adders, multiplexers, ALUs
- **Sequential circuits** - Flip-flops, registers, state machines
- **Basic CPU organization** - Datapath, control unit
- **Instruction sets (ISA)** - What instructions a CPU understands
- **Assembly language basics** - Human-readable machine code
- **Memory hierarchy concept** - Registers, cache, RAM, disk

**Intermediate Topics:**
- **Pipelining** - Doing multiple instructions at once
- **Cache design and behavior** - How caches work, cache hits/misses
- **Virtual memory** - Each program thinks it has all the memory
- **I/O and interrupts** - How computers interact with devices

**Advanced Topics:**
- **Superscalar and out-of-order execution** - Advanced parallelism
- **Branch prediction** - Guessing which way branches go
- **Memory consistency models** - How multiple cores see memory
- **GPU architecture** - Massively parallel processors
- **Specialized accelerators** - TPUs, FPGAs, ASICs
- **Hardware security** - Spectre, Meltdown, side channels

**Why learn this:**
- Understand why your code is slow (or fast)
- Write performance-critical code
- Understand security vulnerabilities
- Design embedded systems

**What can you build with this:**
- High-performance software
- Embedded systems
- Custom hardware accelerators
- Understanding for systems programming

---

#### **B. Operating Systems**
*The software that manages hardware and runs programs*

**Beginner Topics:**
- **What an OS does** - Resource management, abstraction
- **Processes** - Running programs, process states
- **Threads** - Lightweight processes within a process
- **CPU scheduling** - Which process runs when?
- **Memory management basics** - Allocating memory to programs
- **File systems basics** - How files are stored and organized
- **I/O basics** - How programs interact with devices

**Intermediate Topics:**
- **Virtual memory in depth** - Paging, page tables, TLBs
- **Synchronization** - Locks, semaphores, monitors
- **Deadlock** - When processes wait forever
- **File system implementation** - inodes, directories, journaling
- **I/O scheduling and device drivers**
- **System calls** - How programs ask the OS for help

**Advanced Topics:**
- **Advanced scheduling** - Real-time scheduling, multicore scheduling
- **Advanced memory management** - Page replacement, working sets
- **Advanced file systems** - Crash consistency, log-structured FS, copy-on-write
- **OS security** - Access control, isolation, capabilities
- **Virtualization** - Running multiple OSes on one machine
- **Kernel design** - Monolithic vs microkernel, exokernels

**Why learn this:**
- Understand how programs actually run
- Write systems software
- Debug performance issues
- Build reliable software that interacts with OS correctly

**What can you build with this:**
- Operating systems (or contribute to Linux, etc.)
- Device drivers
- System utilities
- High-performance servers
- Virtualization/container systems

---

#### **C. Computer Networks**
*How computers communicate with each other*

**Beginner Topics:**
- **Network architecture** - Layered model (OSI, TCP/IP)
- **Application layer** - HTTP, DNS, protocols you use
- **Transport layer basics** - TCP vs UDP, ports
- **IP addressing** - How computers are identified
- **Routing basics** - How packets find their way
- **Client-server model** - Basic network programming

**Intermediate Topics:**
- **TCP in depth** - Connection setup, flow control, congestion control
- **Routing algorithms** - Distance vector, link state
- **Network layer in depth** - IP, subnetting, NAT
- **Link layer** - Ethernet, WiFi, MAC addresses
- **Socket programming** - Writing networked applications

**Advanced Topics:**
- **Advanced routing** - BGP, internet routing
- **Network security** - Firewalls, VPNs, intrusion detection
- **Quality of Service (QoS)** - Prioritizing traffic
- **Software-Defined Networking (SDN)** - Programmable networks
- **Datacenter networking** - At scale
- **Wireless networking** - 5G, protocols, challenges
- **Network protocols design** - Creating new protocols

**Why learn this:**
- Build web applications that actually work well
- Understand distributed systems
- Debug network issues
- Build networked services

**What can you build with this:**
- Web servers, APIs
- Network monitoring tools
- VPNs, proxies
- P2P systems
- Any networked application

---

#### **D. Distributed Systems**
*Systems that run across multiple machines*

**Beginner Topics:**
- **Why distributed?** - Scale, fault tolerance, geography
- **Client-server architecture**
- **Remote Procedure Calls (RPC)** - Calling functions on other machines
- **Time and ordering** - Logical clocks, happens-before
- **Replication basics** - Copying data for reliability/performance

**Intermediate Topics:**
- **Consistency models** - Strong consistency, eventual consistency
- **Consensus basics** - Getting machines to agree
- **CAP theorem** - Consistency, Availability, Partition tolerance
- **Distributed transactions** - Two-phase commit
- **Fault tolerance** - Handling failures
- **MapReduce** - Processing large datasets

**Advanced Topics:**
- **Consensus algorithms** - Paxos, Raft
- **Byzantine fault tolerance** - Handling malicious actors
- **Distributed databases** - Sharding, replication strategies
- **Coordination services** - ZooKeeper, etcd
- **Stream processing** - Real-time data processing
- **Microservices architecture**
- **Service mesh**

**Why learn this:**
- Build scalable systems (most modern apps are distributed)
- Understand cloud computing
- Build reliable services
- Handle big data

**What can you build with this:**
- Cloud services
- Scalable web applications
- Distributed databases
- Big data processing systems
- Blockchain/cryptocurrency systems

---

#### **E. Databases**
*Storing and retrieving data efficiently*

**Beginner Topics:**
- **Relational model** - Tables, rows, columns
- **SQL** - Querying databases
- **Database design** - Schema design, normalization
- **Indexes** - Making queries fast
- **Transactions basics** - ACID properties

**Intermediate Topics:**
- **Query optimization** - How databases execute queries efficiently
- **B-trees** - The data structure behind most databases
- **Concurrency control** - Multiple users accessing data
- **Recovery and logging** - Not losing data on crashes
- **Storage engines** - How data is physically stored

**Advanced Topics:**
- **Distributed databases** - Sharding, replication
- **NoSQL databases** - Key-value, document, column, graph stores
- **NewSQL** - Modern distributed SQL databases
- **Query processing in depth** - Join algorithms, optimization
- **Database internals** - Building a database from scratch
- **Time-series databases, specialized databases**

**Why learn this:**
- Every application needs data storage
- Understand performance bottlenecks
- Design efficient data models
- Build data-intensive applications

**What can you build with this:**
- Database systems
- Data analytics tools
- Applications with complex data needs
- Data warehouses

---

#### **F. Compilers & Programming Languages**
*How programming languages work*

**Beginner Topics:**
- **What compilers do** - Source code → machine code
- **Lexical analysis** - Breaking code into tokens
- **Parsing** - Understanding structure (syntax trees)
- **Type systems basics** - Static vs dynamic typing
- **Interpretation vs compilation**

**Intermediate Topics:**
- **Semantic analysis** - Understanding meaning
- **Intermediate representations** - Between source and machine code
- **Code generation** - Producing machine code
- **Optimization basics** - Making code faster
- **Runtime systems** - What happens when programs run

**Advanced Topics:**
- **Advanced optimization** - Loop optimization, inlining, etc.
- **Garbage collection** - Automatic memory management
- **Type theory** - Deep understanding of types
- **Program analysis** - Understanding what programs do
- **JIT compilation** - Compiling while running
- **Language design** - Creating new programming languages

**Why learn this:**
- Understand how your code actually runs
- Build domain-specific languages
- Write better code (understanding compiler optimizations)
- Build interpreters, compilers

**What can you build with this:**
- Programming languages
- Compilers for existing languages
- Static analysis tools
- Code optimization tools
- DSLs (Domain-Specific Languages)

---

## 3. Software Engineering

### **What is this domain about?**
Software Engineering is about building software that works, can be maintained, and can evolve. It's not just about writing code - it's about building systems that multiple people can work on, that last years, that can be tested and debugged. It's the discipline of making software development sustainable at scale.

### **Core Areas:**

#### **A. Programming Fundamentals**
*Actually writing code well*

**Beginner Topics:**
- **Basic programming** - Variables, control flow, functions
- **Data structures** - Using lists, maps, sets effectively
- **Object-oriented programming** - Classes, inheritance, polymorphism
- **Functional programming basics** - Pure functions, immutability
- **Error handling** - Try/catch, error codes, validation
- **Basic I/O** - Reading files, user input
- **String manipulation, basic algorithms**

**Intermediate Topics:**
- **Design patterns** - Common solutions (Factory, Observer, Strategy, etc.)
- **SOLID principles** - Good OO design
- **Refactoring** - Improving code without changing behavior
- **Code organization** - Modules, packages, separation of concerns
- **Concurrency basics** - Threads, locks, race conditions
- **Memory management** - When it matters (C/C++), garbage collection

**Advanced Topics:**
- **Advanced language features** - Metaprogramming, reflection, generics
- **Advanced functional programming** - Monads, higher-order abstractions
- **Advanced concurrency** - Async/await, actors, CSP
- **Performance optimization** - Profiling, algorithmic improvements
- **Memory optimization** - Cache-friendly code, memory pools

**Why learn this:**
- Write code that works and is maintainable
- Collaborate with other developers
- Build real products
- Foundation for everything else

**What can you build with this:**
- Any software application
- Tools and utilities
- Libraries and frameworks

---

#### **A. Software Design & Architecture**
*Structuring large systems*

**Beginner Topics:**
- **Modularity** - Breaking systems into pieces
- **Interfaces and APIs** - How components talk
- **Abstraction** - Hiding complexity
- **Coupling and cohesion** - How components relate
- **Basic design patterns** - Already covered in programming

**Intermediate Topics:**
- **Architectural patterns:**
  - **Layered architecture** - Presentation, business logic, data
  - **MVC (Model-View-Controller)** - Separating concerns in apps
  - **Client-server** - Already covered in networks
  - **Microservices vs monolith** - Different ways to structure systems
- **API design** - RESTful APIs, GraphQL
- **Database design** - Schema design, normalization
- **Component-based design**

**Advanced Topics:**
- **Advanced architectures:**
  - **Event-driven architecture** - Systems that react to events
  - **CQRS (Command Query Responsibility Segregation)**
  - **Hexagonal architecture** - Ports and adapters
  - **Service-oriented architecture (SOA)**
- **Domain-driven design** - Modeling complex domains
- **Scalability patterns** - Load balancing, caching, sharding
- **System design** - Designing large distributed systems

**Why learn this:**
- Build systems that don't turn into unmaintainable messes
- Design scalable systems
- Make good technical decisions
- Lead technical projects

**What can you build with this:**
- Large applications
- Scalable web services
- Complex systems that evolve over time

---

#### **C. Testing & Quality**
*Making sure software works*

**Beginner Topics:**
- **Unit testing** - Testing individual functions/classes
- **Test-driven development (TDD)** - Write tests first
- **Basic debugging** - Using debuggers, print statements
- **Code review** - Having others check your code

**Intermediate Topics:**
- **Integration testing** - Testing components together
- **Functional/end-to-end testing** - Testing whole system
- **Test coverage** - How much code is tested
- **Mocking and stubbing** - Isolating what you're testing
- **Continuous integration** - Automatically running tests
- **Static analysis** - Finding bugs without running code

**Advanced Topics:**
- **Property-based testing** - Testing general properties
- **Formal verification** - Mathematically proving correctness
- **Performance testing** - Load testing, stress testing
- **Security testing** - Finding vulnerabilities
- **Chaos engineering** - Deliberately breaking things to test resilience
- **Testing distributed systems** - Very hard

**Why learn this:**
- Build software that actually works
- Catch bugs early
- Refactor with confidence
- Build reliable systems

**What can you build with this:**
- Reliable software
- Testing frameworks
- Analysis tools

---

#### **D. Software Development Processes**
*How teams build software*

**Beginner Topics:**
- **Version control** - Git basics
- **Agile basics** - Sprints, user stories
- **Code review practices**
- **Documentation basics**

**Intermediate Topics:**
- **Git advanced** - Branching strategies, rebasing
- **CI/CD** - Continuous integration, continuous deployment
- **Agile methodologies** - Scrum, Kanban
- **Project estimation**
- **Requirements gathering**
- **Technical documentation**

**Advanced Topics:**
- **DevOps** - Development and operations together
- **Site Reliability Engineering (SRE)** - Running reliable services
- **Software project management**
- **Team dynamics and collaboration**
- **Legacy system maintenance**

**Why learn this:**
- Work effectively in teams
- Ship software regularly
- Maintain software over time
- Professional development practices

---

## 4. Artificial Intelligence & Machine Learning

### **What is this domain about?**
AI/ML is about making computers learn from data and make intelligent decisions. Instead of explicitly programming rules, you train models on examples. This field has exploded in recent years and now powers everything from recommendation systems to self-driving cars to ChatGPT.

### **Core Areas:**

#### **A. Classical Machine Learning**
*Traditional ML before deep learning took over*

**Beginner Topics:**
- **Supervised learning basics:**
  - **Linear regression** - Predicting numbers
  - **Logistic regression** - Classification (yes/no questions)
  - **Decision trees** - Tree-based decisions
- **Model evaluation** - Training vs test sets, accuracy metrics
- **Overfitting and underfitting** - Too complex vs too simple
- **Feature engineering** - Choosing/creating good input features
- **Basic data preprocessing** - Normalization, handling missing data

**Intermediate Topics:**
- **More algorithms:**
  - **Support Vector Machines (SVM)** - Maximum margin classification
  - **Random forests** - Ensemble of decision trees
  - **Gradient boosting** - XGBoost, LightGBM
  - **K-nearest neighbors** - Simple but effective
  - **Naive Bayes** - Probabilistic classification
- **Unsupervised learning:**
  - **Clustering** - K-means, hierarchical clustering
  - **Dimensionality reduction** - PCA, t-SNE
  - **Anomaly detection**
- **Cross-validation** - Better model evaluation
- **Hyperparameter tuning**
- **Bias-variance tradeoff**

**Advanced Topics:**
- **Ensemble methods in depth**
- **Bayesian methods** - Gaussian processes, Bayesian optimization
- **Online learning** - Learning from streams
- **Semi-supervised learning** - Learning from little labeled data
- **Transfer learning** - Using knowledge from one task for another
- **AutoML** - Automating ML

**Why learn this:**
- Build practical ML systems (still very relevant!)
- Understand foundations before deep learning
- Often simpler and more interpretable than deep learning
- Works great on structured/tabular data

**What can you build with this:**
- Recommendation systems
- Fraud detection
- Predictive analytics
- Customer churn prediction
- Any classification/regression task

---

#### **B. Neural Networks & Deep Learning**
*Modern AI powered by neural networks*

**Beginner Topics:**
- **What are neural networks?** - Layers of artificial neurons
- **Feedforward networks** - Basic architecture
- **Backpropagation** - How networks learn
- **Gradient descent** - Optimization algorithm
- **Activation functions** - ReLU, sigmoid, tanh
- **Loss functions** - What we're trying to minimize
- **Training neural networks** - Epochs, batches, learning rate

**Intermediate Topics:**
- **Convolutional Neural Networks (CNNs)** - For images
  - Convolution layers, pooling
  - Classic architectures (LeNet, AlexNet, VGG, ResNet)
- **Recurrent Neural Networks (RNNs)** - For sequences
  - LSTMs, GRUs
  - Applications to text, time series
- **Regularization techniques:**
  - Dropout, batch normalization
  - Data augmentation
  - Early stopping
- **Optimization algorithms** - Adam, RMSprop, etc.
- **Transfer learning** - Using pre-trained models

**Advanced Topics:**
- **Advanced architectures:**
  - **Transformers** - Attention mechanism, the basis of GPT/BERT
  - **Attention mechanisms**
  - **Graph neural networks**
  - **Neural architecture search**
- **Generative models:**
  - **GANs (Generative Adversarial Networks)** - Generating images
  - **VAEs (Variational Autoencoders)**
  - **Diffusion models** - Stable Diffusion, DALL-E
- **Reinforcement learning in depth:**
  - Q-learning, policy gradients
  - Actor-critic methods
  - Deep RL (DQN, A3C, PPO)
  - Applications to games, robotics
- **Meta-learning** - Learning to learn
- **Few-shot learning** - Learning from few examples
- **Neural network interpretability** - Understanding what networks learn

**Why learn this:**
- Build state-of-the-art AI systems
- Work with images, text, audio
- Understand modern AI
- Build AI products

**What can you build with this:**
- Image recognition systems
- Natural language processing applications
- Generative AI (text, images)
- Game AI
- Autonomous systems

---

#### **C. Natural Language Processing (NLP)**
*Making computers understand human language*

**Beginner Topics:**
- **Text preprocessing** - Tokenization, stemming, lemmatization
- **Bag of words, TF-IDF** - Representing text as numbers
- **Text classification** - Spam detection, sentiment analysis
- **Named entity recognition** - Finding names, places, etc.

**Intermediate Topics:**
- **Word embeddings** - Word2Vec, GloVe
- **Language modeling** - Predicting next word
- **Sequence-to-sequence models** - Translation, summarization
- **Parsing and syntax** - Understanding grammar

**Advanced Topics:**
- **Transformers for NLP** - BERT, GPT, T5
- **Large language models** - GPT-3, GPT-4, LLaMA
- **Fine-tuning LLMs**
- **Prompt engineering**
- **Question answering systems**
- **Dialogue systems**
- **Machine translation at scale**

**Why learn this:**
- Build chatbots, virtual assistants
- Analyze text data at scale
- Build search engines
- Understanding/generating human language

**What can you build with this:**
- Chatbots and virtual assistants
- Sentiment analysis tools
- Translation systems
- Text generation applications
- Document understanding systems

---

#### **D. Computer Vision**
*Making computers see and understand images*

**Beginner Topics:**
- **Image basics** - Pixels, color spaces
- **Basic image processing** - Filtering, edge detection
- **Image classification** - Categorizing images
- **Object detection basics** - Finding objects in images

**Intermediate Topics:**
- **CNNs for vision** - Already covered in DL
- **Object detection** - R-CNN, YOLO, etc.
- **Semantic segmentation** - Labeling every pixel
- **Face recognition**
- **Image preprocessing and augmentation**

**Advanced Topics:**
- **Instance segmentation** - Separating individual objects
- **3D vision** - Depth estimation, 3D reconstruction
- **Video understanding** - Action recognition, tracking
- **Generative vision** - GANs for images, style transfer
- **Vision transformers** - ViT
- **Multi-modal models** - CLIP (text + images)

**Why learn this:**
- Build systems that see
- Autonomous vehicles
- Medical image analysis
- Augmented reality

**What can you build with this:**
- Image classification apps
- Object detection systems
- Facial recognition
- Medical diagnosis tools
- Autonomous robots

---

#### **E. Reinforcement Learning**
*Learning through trial and error*

**Beginner Topics:**
- **RL basics** - Agent, environment, rewards
- **Markov Decision Processes**
- **Q-learning** - Learning value of actions
- **Policy vs value methods**

**Intermediate Topics:**
- **Deep Q-Networks (DQN)**
- **Policy gradient methods**
- **Actor-critic methods**
- **Monte Carlo tree search** - For games

**Advanced Topics:**
- **Advanced RL algorithms** - PPO, SAC, TD3
- **Multi-agent RL**
- **Model-based RL**
- **Inverse RL** - Learning from demonstrations
- **RL for robotics**
- **Safe RL**

**Why learn this:**
- Build game AI
- Train robots
- Optimize complex systems
- Autonomous agents

**What can you build with this:**
- Game playing agents
- Robotic control systems
- Optimization systems
- Autonomous agents

---

#### **F. AI Ethics & Safety**
*Responsible AI*

**Topics:**
- **Bias and fairness** - Ensuring AI is fair
- **Interpretability** - Understanding AI decisions
- **Privacy** - Protecting data in ML
- **AI safety** - Ensuring AI systems are safe
- **Adversarial examples** - Fooling AI systems
- **Alignment problem** - Making AI do what we want

**Why learn this:**
- Build responsible AI systems
- Understand risks
- Comply with regulations
- Social responsibility

---

## 5. Hardware & Electronics

### **What is this domain about?**
This is about the physical machines - circuits, processors, embedded systems. It's where software meets the real world. If you want to build robots, IoT devices, or just understand how computers physically work, this is your domain.

### **Core Areas:**

#### **A. Digital Logic & Circuit Design**
*The foundation of all digital systems*

**Beginner Topics:**
- **Boolean algebra** - AND, OR, NOT, logic operations
- **Logic gates** - Physical implementations of logic
- **Combinational circuits:**
  - Adders, subtractors
  - Multiplexers, demultiplexers
  - Encoders, decoders
- **Sequential circuits:**
  - Flip-flops (SR, D, JK, T)
  - Registers
  - Counters
- **Finite state machines** - Circuits with states

**Intermediate Topics:**
- **Timing and clocking** - Synchronous vs asynchronous
- **Memory circuits** - RAMs, ROMs
- **ALU design** - Arithmetic Logic Unit
- **Simple processor design** - Connecting the pieces

**Advanced Topics:**
- **VLSI design** - Very Large Scale Integration
- **FPGA programming** - Reconfigurable hardware
- **ASIC design** - Custom chips
- **Low-power design**
- **Hardware description languages** - Verilog, VHDL

**Why learn this:**
- Understand how computers physically work
- Design custom hardware
- Work with FPGAs
- Optimize for performance/power

**What can you build with this:**
- Custom processors
- Hardware accelerators
- Digital circuits
- FPGAs for specific tasks

---

#### **B. Embedded Systems**
*Computers in everything*

**Beginner Topics:**
- **Microcontrollers basics** - Arduino, etc.
- **GPIO (General Purpose I/O)** - Reading sensors, controlling outputs
- **Digital I/O** - LEDs, buttons, switches
- **Analog I/O** - ADC (reading analog sensors), DAC
- **Serial communication** - UART, talking to other devices
- **Basic sensors** - Temperature, light, motion
- **Basic actuators** - Motors, servos, relays

**Intermediate Topics:**
- **Communication protocols:**
  - I2C, SPI - Talking to sensors/devices
  - CAN bus - Automotive
  - USB basics
- **Timers and interrupts** - Precise timing, reacting to events
- **PWM (Pulse Width Modulation)** - Motor control, dimming LEDs
- **Power management** - Battery operation, sleep modes
- **Real-time constraints** - Meeting deadlines
- **Embedded operating systems** - FreeRTOS, etc.

**Advanced Topics:**
- **Real-time systems** - Hard real-time guarantees
- **DMA (Direct Memory Access)** - Efficient I/O
- **Hardware debugging** - Logic analyzers, oscilloscopes
- **Bootloaders and firmware updates**
- **Security in embedded systems**
- **Wireless embedded** - BLE, WiFi, LoRa

**Why learn this:**
- Build IoT devices
- Build robots
- Control physical systems
- Understand how devices work

**What can you build with this:**
- IoT devices
- Robots
- Home automation
- Wearables
- Sensor networks
- Custom hardware devices

---

#### **C. Robotics**
*Making machines that move and interact with the world*

**Beginner Topics:**
- **Robot components:**
  - Motors (DC, stepper, servo)
  - Sensors (distance, IMU, encoders)
  - Power systems
- **Basic control** - Moving motors, reading sensors
- **Robot kinematics basics** - How robots move
- **Simple navigation** - Following lines, avoiding obstacles

**Intermediate Topics:**
- **Robot kinematics** - Forward and inverse kinematics
- **Motion planning** - Path planning, obstacle avoidance
- **Localization** - Knowing where you are
- **Mapping** - Building maps of environment
- **SLAM** - Simultaneous Localization and Mapping
- **Sensor fusion** - Combining multiple sensors
- **PID control** - Feedback control systems

**Advanced Topics:**
- **Advanced motion planning** - RRT, PRM, etc.
- **Robot dynamics** - Forces and torques
- **Advanced control** - Model predictive control, adaptive control
- **Computer vision for robotics**
- **Machine learning for robotics**
- **Manipulation** - Grasping, manipulation planning
- **Humanoid robotics**
- **Swarm robotics** - Multiple robots cooperating

**Why learn this:**
- Build robots (obviously)
- Autonomous vehicles
- Drones
- Industrial automation

**What can you build with this:**
- Mobile robots
- Drones
- Robot arms
- Autonomous vehicles
- Warehouse automation

---

#### **D. Signal Processing**
*Processing sensor data, audio, images in real-time*

**Beginner Topics:**
- **Signals and systems basics** - Time domain, frequency domain
- **Sampling** - Continuous to discrete
- **Basic filtering** - Low-pass, high-pass filters
- **Fourier transform basics** - Frequency analysis

**Intermediate Topics:**
- **Digital filters** - IIR, FIR filters
- **FFT** - Fast Fourier Transform
- **Spectral analysis**
- **Convolution**
- **Audio processing basics**

**Advanced Topics:**
- **Advanced filtering** - Kalman filters, particle filters
- **Wavelet transforms**
- **Adaptive filtering**
- **Real-time signal processing**
- **Multi-rate signal processing**

**Why learn this:**
- Process sensor data
- Audio applications
- Communications systems
- Control systems

**What can you build with this:**
- Audio processing applications
- Sensor data processing
- Communications systems
- Control systems for robots

---

## 6. Human-Computer Interaction (HCI)

### **What is this domain about?**
HCI is about making technology usable, useful, and enjoyable for humans. It's part design, part psychology, part engineering. Good HCI is invisible - the software just works the way people expect.

### **Core Areas:**

#### **A. User Interface Design**
*Designing interfaces people can use*

**Beginner Topics:**
- **UI principles:**
  - Consistency
  - Feedback
  - Affordances
  - Constraints
- **Visual design basics** - Layout, color, typography
- **Interaction patterns** - Buttons, forms, navigation
- **Mobile vs desktop design**
- **Wireframing and mockups**

**Intermediate Topics:**
- **Design systems** - Consistent UI components
- **Responsive design** - Working on different screen sizes
- **Accessibility basics** - Making UIs usable by everyone
- **Animation and transitions** - Making UIs feel alive
- **Information architecture** - Organizing information

**Advanced Topics:**
- **Advanced accessibility** - Screen readers, keyboard navigation
- **Internationalization** - Supporting multiple languages
- **Design patterns for complex applications**
- **Cross-platform design**

**Why learn this:**
- Build software people actually want to use
- Make better products
- Understanding users

**What can you build with this:**
- User-friendly applications
- Mobile apps
- Web applications
- Design systems

---

#### **B. User Experience (UX)**
*The whole experience of using a product*

**Beginner Topics:**
- **User research** - Understanding users
- **User personas** - Who are your users?
- **User journeys** - How users accomplish tasks
- **Usability testing** - Watching people use your software
- **Prototyping** - Quick mockups to test ideas

**Intermediate Topics:**
- **Advanced research methods** - Surveys, interviews, ethnography
- **A/B testing** - Testing different designs
- **Analytics** - Understanding how users behave
- **UX metrics** - Measuring success
- **Design thinking**

**Advanced Topics:**
- **Behavioral psychology** - Why users do what they do
- **Persuasive design** - Influencing behavior
- **UX at scale** - Large systems
- **Ethical design** - Dark patterns and avoiding them

**Why learn this:**
- Build products people love
- Understand users deeply
- Make better product decisions

---

#### **C. Novel Interfaces**
*Beyond keyboard and mouse*

**Topics:**
- **Voice interfaces** - Alexa, Siri
- **Gesture interfaces** - Kinect, Leap Motion
- **VR/AR interfaces** - Spatial computing
- **Brain-computer interfaces**
- **Tangible interfaces** - Physical manipulation
- **Wearable interfaces**

**Why learn this:**
- Explore new interaction paradigms
- Build future interfaces
- Accessibility

---

## 7. Graphics & Vision

### **What is this domain about?**
This is about creating and understanding visual information. Computer graphics creates images; computer vision understands them. If you want to build games, visual effects, or systems that see, this is your domain.

### **Core Areas:**

#### **A. Computer Graphics**
*Creating images with computers*

**Beginner Topics:**
- **2D graphics:**
  - Pixels, rasterization
  - Drawing lines, circles
  - Transformations (translate, rotate, scale)
  - Clipping
- **Color models** - RGB, HSV, etc.
- **3D basics:**
  - 3D coordinates, vectors
  - Transformations in 3D (matrices)
  - Perspective projection
- **Graphics APIs basics** - OpenGL, DirectX, WebGL

**Intermediate Topics:**
- **3D rendering pipeline:**
  - Vertex processing
  - Rasterization
  - Fragment processing
- **Lighting models:**
  - Phong shading
  - Blinn-Phong
  - Materials
- **Texture mapping** - Putting images on 3D objects
- **Hidden surface removal** - Z-buffer
- **Scene graphs** - Organizing 3D scenes

**Advanced Topics:**
- **Advanced rendering:**
  - Ray tracing - Physically accurate lighting
  - Path tracing - Even more accurate
  - Global illumination
  - Physically-based rendering (PBR)
- **Advanced texturing:**
  - Normal mapping, displacement mapping
  - Procedural textures
- **Animation:**
  - Keyframe animation
  - Skeletal animation
  - Physics-based animation
- **Real-time rendering** - Games, VR
- **GPU programming** - Shaders, compute shaders
- **Volume rendering** - Medical imaging, etc.

**Why learn this:**
- Build games
- Create visual effects
- Build visualization tools
- VR/AR applications

**What can you build with this:**
- Video games
- 3D modeling tools
- Animation software
- Visual effects
- Simulations

---

#### **B. Geometry Processing**
*Working with 3D shapes*

**Topics:**
- **Mesh representations** - How to represent 3D shapes
- **Mesh processing** - Smoothing, simplification
- **Parametric curves and surfaces** - Bezier, B-splines
- **Solid modeling** - CSG, boundary representations
- **Computational geometry** - Geometric algorithms

**Why learn this:**
- 3D modeling software
- CAD systems
- 3D printing

---

#### **C. Computer Vision**
*(Already covered in AI/ML section - included here for completeness)*

**Connection:** Vision is the inverse of graphics - graphics creates images, vision understands them. Often uses similar math (geometry, projections) but opposite direction.

---

## 8. Security & Privacy

### **What is this domain about?**
Security is about protecting systems, data, and users from attackers. Privacy is about controlling who has access to information. In our connected world, this is increasingly critical.

### **Core Areas:**

#### **A. Cryptography**
*The math of secrecy*

**Beginner Topics:**
- **Symmetric encryption** - Same key for encrypt and decrypt
  - AES, ChaCha20
  - Block ciphers, stream ciphers
- **Asymmetric encryption** - Public key crypto
  - RSA, Elliptic Curve
  - Key exchange (Diffie-Hellman)
- **Hash functions** - One-way functions
  - SHA-256, etc.
  - Applications: passwords, integrity
- **Digital signatures** - Proving authenticity
- **MACs** - Message authentication codes

**Intermediate Topics:**
- **Cryptographic protocols:**
  - TLS/SSL - Secure web
  - SSH - Secure remote access
  - Signal protocol - Secure messaging
- **Key management** - Storing and using keys safely
- **Certificates and PKI** - Web of trust
- **Random number generation** - Critical for security

**Advanced Topics:**
- **Advanced cryptography:**
  - Zero-knowledge proofs
  - Homomorphic encryption - Computing on encrypted data
  - Multi-party computation
  - Post-quantum cryptography - Quantum-resistant
- **Cryptanalysis** - Breaking crypto
- **Side-channel attacks** - Attacking implementations
- **Blockchain and cryptocurrencies**

**Why learn this:**
- Build secure systems
- Understand how security actually works
- Protect privacy
- Essential knowledge for many systems

**What can you build with this:**
- Secure communication systems
- Cryptocurrency systems
- Privacy-preserving systems
- Secure storage

---

#### **B. System Security**
*Protecting software systems*

**Beginner Topics:**
- **Common vulnerabilities:**
  - Buffer overflows
  - SQL injection
  - Cross-site scripting (XSS)
  - Cross-site request forgery (CSRF)
- **Access control** - Who can do what
- **Authentication** - Proving identity
- **Authorization** - What you're allowed to do
- **Secure coding practices**

**Intermediate Topics:**
- **Web security:**
  - OWASP Top 10
  - Secure session management
  - Content Security Policy
- **OS security:**
  - Process isolation
  - Sandboxing
  - Capabilities
- **Network security:**
  - Firewalls
  - VPNs
  - Intrusion detection
- **Security testing** - Finding vulnerabilities

**Advanced Topics:**
- **Advanced exploitation** - Binary exploitation, ROP chains
- **Malware analysis**
- **Reverse engineering**
- **Fuzzing** - Automated vulnerability finding
- **Formal verification for security**
- **Hardware security** - TPMs, secure enclaves

**Why learn this:**
- Build secure systems
- Understand attacks
- Protect users
- Security careers

**What can you build with this:**
- Secure applications
- Security tools
- Pentesting tools
- Malware analysis tools

---

#### **C. Privacy**
*Protecting personal information*

**Topics:**
- **Privacy principles** - Anonymity, unlinkability
- **Privacy-preserving technologies:**
  - Tor - Anonymous communication
  - VPNs
  - Private information retrieval
  - Differential privacy - Privacy in data analysis
- **Data minimization**
- **Privacy regulations** - GDPR, CCPA
- **Privacy in ML** - Federated learning, etc.

**Why learn this:**
- Build privacy-respecting systems
- Comply with regulations
- Protect users

---

## 9. Specialized Applications

### **What is this domain about?**
These are areas where computer science is applied to specific domains. Each combines CS with another field.

### **Areas:**

#### **A. Computational Biology / Bioinformatics**
*Using CS to understand biology*

**Topics:**
- Sequence alignment
- Genome assembly
- Protein structure prediction
- Drug discovery
- Systems biology
- Evolutionary algorithms

**Why learn this:**
- Advance medicine
- Understand life
- Personalized medicine

---

#### **B. Computational Science / Scientific Computing**
*Using computers to do science*

**Topics:**
- Numerical methods
- Simulation (physics, chemistry, climate)
- High-performance computing
- Parallel computing
- Optimization
- Visualization

**Why learn this:**
- Advance science
- Engineering simulations
- Climate modeling

---

#### **C. Quantum Computing**
*Computing with quantum mechanics*

**Topics:**
- Quantum bits (qubits)
- Quantum gates
- Quantum algorithms (Shor's, Grover's)
- Quantum error correction
- Current quantum computers

**Why learn this:**
- Future of computing
- Break current cryptography
- Solve certain problems faster

---

#### **D. Game Development**
*Making games*

**Topics:**
- Game engines (Unity, Unreal)
- Game physics
- Game AI
- Rendering for games
- Multiplayer networking
- Game design

**Why learn this:**
- Make games
- Entertainment
- Applies many CS areas

---

#### **E. Financial Technology (FinTech)**
*Technology for finance*

**Topics:**
- Algorithmic trading
- Risk modeling
- Blockchain/cryptocurrency
- Payment systems
- Fraud detection

**Why learn this:**
- Build financial systems
- Trading systems
- Cryptocurrency

---

# Stack View - How It All Connects

This section shows how all the domains connect, from the physical hardware up to applications.

## The Computing Stack

```
┌─────────────────────────────────────────────────┐
│         APPLICATIONS & USER EXPERIENCE          │  ← What users interact with
├─────────────────────────────────────────────────┤
│            APPLICATION SOFTWARE                 │  ← Web apps, mobile apps, desktop apps
├─────────────────────────────────────────────────┤
│          DEVELOPMENT FRAMEWORKS                 │  ← React, Django, TensorFlow, etc.
├─────────────────────────────────────────────────┤
│         PROGRAMMING LANGUAGES                   │  ← Python, JavaScript, C++, etc.
├─────────────────────────────────────────────────┤
│              RUNTIME SYSTEMS                    │  ← Interpreters, VMs, garbage collectors
├─────────────────────────────────────────────────┤
│            OPERATING SYSTEM                     │  ← Windows, Linux, macOS, iOS, Android
├─────────────────────────────────────────────────┤
│          SYSTEM LIBRARIES                       │  ← libc, system calls, drivers
├─────────────────────────────────────────────────┤
│          HARDWARE ABSTRACTION                   │  ← Bootloader, BIOS/UEFI
├─────────────────────────────────────────────────┤
│        COMPUTER ARCHITECTURE                    │  ← CPU, Memory, I/O
├─────────────────────────────────────────────────┤
│          DIGITAL LOGIC                          │  ← Gates, circuits, transistors
├─────────────────────────────────────────────────┤
│        PHYSICS / ELECTRONICS                    │  ← Actual physical components
└─────────────────────────────────────────────────┘
```

## Stack Breakdown by Level

### **Level 1: Physics & Electronics**
**What:** Actual physical components - transistors, wires, electricity

**Domains involved:**
- Physics
- Electrical engineering
- Materials science

**What you need to know:**
- Beginner: Ohm's law, basic circuits, how transistors work
- Advanced: Semiconductor physics, quantum effects

**Connection to next level:** Transistors are combined to make logic gates

---

### **Level 2: Digital Logic**
**What:** Logic gates (AND, OR, NOT) and circuits made from them

**Domains involved:**
- Digital Logic & Circuit Design (from Hardware domain)

**What you need to know:**
- Beginner: Boolean algebra, basic gates, combinational circuits
- Intermediate: Sequential circuits, state machines
- Advanced: Circuit design, timing, VLSI

**Key concepts:**
- Everything is 1s and 0s
- Gates implement logical operations
- Circuits have state (memory)

**Connection to next level:** Logic circuits are organized into computer components

---

### **Level 3: Computer Architecture**
**What:** CPUs, memory, I/O - how computers are organized

**Domains involved:**
- Computer Architecture (from Systems domain)

**What you need to know:**
- Beginner: CPU basics, memory hierarchy, instruction sets
- Intermediate: Pipelining, caches, virtual memory
- Advanced: Superscalar execution, multicore, GPUs

**Key concepts:**
- Fetch-execute cycle
- Memory hierarchy (registers → cache → RAM → disk)
- Instruction set architecture (what instructions CPU understands)
- Parallelism

**Connection to next level:** Architecture provides abstraction for OS

---

### **Level 4: Hardware Abstraction / Firmware**
**What:** Bootloader, BIOS/UEFI - initializing hardware

**Domains involved:**
- Systems (Computer Architecture, OS)
- Embedded Systems

**What you need to know:**
- Beginner: What BIOS/bootloader does
- Advanced: Writing bootloaders, firmware

**Key concepts:**
- Bridge between hardware and OS
- Initializes hardware
- Loads operating system

**Connection to next level:** Hands control to operating system

---

### **Level 5: Operating System**
**What:** Manages hardware, runs programs

**Domains involved:**
- Operating Systems (from Systems domain)

**What you need to know:**
- Beginner: What OS does, processes, files
- Intermediate: Memory management, scheduling, file systems
- Advanced: OS internals, building OS components

**Key concepts:**
- Process management (running multiple programs)
- Memory management (giving programs memory)
- File systems (storing data)
- Device drivers (talking to hardware)
- System calls (how programs ask OS for help)

**Key abstraction:** OS hides hardware complexity from applications

**Connection to next level:** OS provides system calls and libraries

---

### **Level 6: System Libraries & Runtime**
**What:** Standard libraries (libc), runtime systems

**Domains involved:**
- Systems (Programming Languages, Compilers)
- Software Engineering

**What you need to know:**
- Beginner: Using standard libraries
- Intermediate: How libraries work, linking
- Advanced: Building runtime systems, garbage collection

**Key concepts:**
- Libraries provide common functionality
- Runtime systems support language features
- Dynamic linking vs static linking

**Connection to next level:** Libraries used by programming languages

---

### **Level 7: Programming Languages**
**What:** High-level languages (Python, Java, C++, etc.)

**Domains involved:**
- Programming Languages & Compilers (from Systems domain)
- Software Engineering

**What you need to know:**
- Beginner: Programming in at least one language
- Intermediate: Multiple languages, paradigms
- Advanced: Language design, compilers

**Key concepts:**
- Abstraction from machine code
- Different paradigms (OOP, functional, etc.)
- Compilation vs interpretation
- Type systems

**Connection to next level:** Languages are used to build frameworks

---

### **Level 8: Development Frameworks & Libraries**
**What:** React, Django, TensorFlow, game engines, etc.

**Domains involved:**
- Software Engineering
- Whatever domain the framework is for (AI/ML, web, etc.)

**What you need to know:**
- Beginner: Using popular frameworks
- Intermediate: Understanding framework internals
- Advanced: Building frameworks

**Key concepts:**
- Higher-level abstractions
- Domain-specific tools
- Productivity multipliers

**Connection to next level:** Frameworks used to build applications

---

### **Level 9: Application Software**
**What:** Actual applications - web apps, mobile apps, etc.

**Domains involved:**
- Software Engineering
- Any application-specific domain

**What you need to know:**
- Beginner: Building simple applications
- Intermediate: Building complex applications
- Advanced: Large-scale systems

**Key concepts:**
- Business logic
- User features
- Integration of everything below

**Connection to next level:** Applications provide user interface

---

### **Level 10: User Experience & Interface**
**What:** What users see and interact with

**Domains involved:**
- Human-Computer Interaction
- Design

**What you need to know:**
- Beginner: UI basics, usability
- Intermediate: UX research, design patterns
- Advanced: Novel interfaces, accessibility

**Key concepts:**
- User-centered design
- Making technology usable
- Psychology of interaction

**This is the top:** Users interact here and everything below supports this

---

## Horizontal Layers (Cut Across the Stack)

Some domains cut across multiple levels of the stack:

### **Networking**
Spans: Hardware (network cards) → OS (network stack) → Application (APIs)

### **Security**
Spans: Hardware (secure enclaves) → OS (isolation) → Application (secure coding)

### **Databases**
Spans: Hardware (storage) → OS (file systems) → Application (query language)

### **AI/ML**
Spans: Hardware (GPUs, TPUs) → Libraries (TensorFlow) → Applications (ML models)

### **Distributed Systems**
Spans: Networking → OS → Applications (distributed databases, microservices)

---

## Data Flow Through the Stack

### **Example: Loading a web page**

1. **You click a link** (User Interface level)
2. **Browser application** handles click (Application level)
3. **JavaScript framework** (React) updates (Framework level)
4. **JavaScript runtime** executes code (Runtime level)
5. **Browser makes HTTP request** using networking APIs
6. **OS network stack** packages data (OS level)
7. **Network driver** talks to network card (Driver level)
8. **Network hardware** sends electrical signals (Hardware level)

Then the reverse on the server side, and the response comes back up the stack.

### **Example: Training an ML model**

1. **You write Python code** (Language level)
2. **TensorFlow framework** provides ML operations (Framework level)
3. **Python runtime** executes (Runtime level)
4. **TensorFlow calls** native libraries (Library level)
5. **Libraries use** GPU drivers (Driver level)
6. **OS schedules** GPU operations (OS level)
7. **GPU hardware** does math (Hardware level)

---

## Where Different Roles Work in the Stack

**Frontend Developer:** Levels 8-10 (Frameworks, Applications, UI)

**Backend Developer:** Levels 6-9 (Runtime, Languages, Frameworks, Applications)

**Systems Programmer:** Levels 5-7 (OS, Libraries, Languages)

**Embedded Engineer:** Levels 2-6 (Digital logic, Architecture, Firmware, OS)

**ML Engineer:** Levels 7-9, using frameworks and building models

**DevOps / SRE:** Levels 5-9, focusing on running systems reliably

**Security Researcher:** All levels - security affects everything

**Computer Architect:** Levels 2-4 (Logic, Architecture, Hardware interface)

---

# Topic Index - Quick Reference

*Alphabetical list of topics with brief descriptions*

**Accessibility:** Making software usable by people with disabilities

**Agile:** Iterative software development methodology

**Algorithms:** Step-by-step procedures for solving problems efficiently

**Android:** Mobile operating system

**API (Application Programming Interface):** How software components communicate

**Architecture (Software):** High-level structure of software systems

**Artificial Intelligence:** Making computers behave intelligently

**Assembly Language:** Low-level programming close to machine code

**Asynchronous Programming:** Handling operations that don't block

**Authentication:** Proving identity

**AutoML:** Automating machine learning

**Autonomous Systems:** Robots, self-driving cars that operate independently

**Backend:** Server-side of applications

**Backpropagation:** How neural networks learn

**Bash:** Unix shell and scripting language

**Bayesian Methods:** Probabilistic approach to inference

**Big Data:** Processing huge datasets

**Big O Notation:** Describing algorithm efficiency

**Binary:** Base-2 number system (0s and 1s)

**Bioinformatics:** Applying CS to biology

**Blockchain:** Distributed ledger technology

**Boolean Logic:** True/false logic

**Bootloader:** Software that starts the OS

**C:** Low-level programming language

**C++:** Object-oriented extension of C

**Cache:** Fast memory close to CPU

**CAP Theorem:** Consistency, Availability, Partition tolerance tradeoff

**Chaos Engineering:** Testing by deliberately breaking things

**CI/CD:** Continuous Integration / Continuous Deployment

**CLI (Command Line Interface):** Text-based interface

**Cloud Computing:** Using remote servers

**CNNs (Convolutional Neural Networks):** Neural networks for images

**Code Review:** Having others check your code

**Compilers:** Translating high-level code to machine code

**Complexity Theory:** Studying how hard problems are

**Computational Biology:** Using CS to understand biology

**Computer Architecture:** How computers are organized

**Computer Graphics:** Creating images with computers

**Computer Networks:** How computers communicate

**Computer Vision:** Making computers see

**Concurrency:** Multiple things happening at once

**CPU (Central Processing Unit):** The "brain" of the computer

**Cryptography:** Secure communication through math

**CUDA:** NVIDIA's platform for GPU programming

**Data Structures:** Ways to organize data (arrays, trees, graphs, etc.)

**Databases:** Systems for storing and retrieving data

**Debugging:** Finding and fixing bugs

**Deep Learning:** Neural networks with many layers

**Design Patterns:** Common solutions to common problems

**DevOps:** Combining development and operations

**Differential Privacy:** Privacy in data analysis

**Digital Logic:** Boolean logic implemented in hardware

**Distributed Systems:** Systems across multiple machines

**Django:** Python web framework

**Docker:** Containerization platform

**Dynamic Programming:** Solving problems by breaking into subproblems

**Embedded Systems:** Computers in devices

**Encryption:** Converting data to secret form

**Ethical Hacking:** Finding vulnerabilities to fix them

**Feature Engineering:** Creating good inputs for ML

**Finite Automata:** Simple computational model

**Firmware:** Software in hardware devices

**Flask:** Python web framework

**FPGA:** Field-Programmable Gate Array

**Frontend:** User-facing part of applications

**Functional Programming:** Programming with pure functions

**GANs (Generative Adversarial Networks):** Generating realistic data

**Git:** Version control system

**GPU (Graphics Processing Unit):** Parallel processor (also for ML)

**Graph Algorithms:** Algorithms on networks

**GraphQL:** Query language for APIs

**Greedy Algorithms:** Making locally optimal choices

**Hashing:** One-way transformation of data

**HCI (Human-Computer Interaction):** Making technology usable

**HTML/CSS:** Web page structure and styling

**HTTP:** Protocol for web communication

**I/O (Input/Output):** Communication with devices

**IDE (Integrated Development Environment):** Software for writing code

**Image Processing:** Manipulating images

**Interpretability:** Understanding AI decisions

**IoT (Internet of Things):** Connected devices

**Java:** Object-oriented programming language

**JavaScript:** Language for web browsers (and beyond)

**Keras:** High-level neural network library

**Kubernetes:** Container orchestration

**Lambda Calculus:** Mathematical model of computation

**Language Models:** AI models that understand/generate text

**LLMs (Large Language Models):** GPT, BERT, etc.

**Linear Algebra:** Math of vectors and matrices

**Linux:** Open-source operating system

**Load Balancing:** Distributing work across servers

**Machine Learning:** Learning from data

**MapReduce:** Processing large datasets in parallel

**Memory Management:** Allocating and freeing memory

**Microservices:** Architecture of small services

**ML Ops:** Operations for machine learning

**Mobile Development:** Building apps for phones

**Multithreading:** Multiple threads in one process

**Natural Language Processing (NLP):** Understanding human language

**Neural Networks:** Computing systems inspired by brains

**Node.js:** JavaScript runtime for servers

**NoSQL:** Non-relational databases

**NP-Complete:** Hardest problems in NP

**Object Detection:** Finding objects in images

**Object-Oriented Programming (OOP):** Programming with objects

**OpenGL:** Graphics API

**Operating Systems:** Software managing hardware

**Optimization:** Finding best solutions

**P vs NP:** Famous unsolved problem in CS

**Parallel Computing:** Using multiple processors

**Parsing:** Analyzing structure of text

**PKI (Public Key Infrastructure):** System for managing keys

**Pointers:** Variables holding memory addresses

**Probability:** Math of uncertainty

**Programming Languages:** How we write code

**Protocols:** Rules for communication

**Python:** Popular high-level language

**PyTorch:** Machine learning framework

**Quantum Computing:** Computing with quantum mechanics

**React:** JavaScript framework for UIs

**Real-Time Systems:** Systems with timing constraints

**Recursion:** Functions calling themselves

**Regression:** Predicting numbers

**Reinforcement Learning:** Learning through trial and error

**REST APIs:** Standard web APIs

**Robotics:** Building robots

**Ruby:** Programming language

**Rust:** Systems programming language with safety

**Scalability:** Handling increased load

**Security:** Protecting systems from attacks

**Semantic Segmentation:** Labeling every pixel

**Sensors:** Devices that measure physical quantities

**Sharding:** Splitting databases across machines

**Shell:** Command-line interface

**Signal Processing:** Processing sensor/audio data

**SLAM:** Simultaneous Localization and Mapping

**Software Architecture:** Organizing large systems

**Software Engineering:** Discipline of building software

**Sorting:** Putting data in order

**SQL:** Language for databases

**SSH:** Secure remote access

**Statistical Learning:** ML with statistical foundations

**Supervised Learning:** Learning from labeled data

**System Calls:** How programs ask OS for help

**TCP/IP:** Internet protocol suite

**TensorFlow:** Machine learning framework

**Testing:** Verifying software works

**Theory of Computation:** What can/can't be computed

**TLS/SSL:** Secure web communication

**Transformer:** Neural network architecture (GPT, BERT)

**Turing Machine:** Abstract model of computation

**TypeScript:** Typed version of JavaScript

**UI (User Interface):** What users see

**Unity:** Game engine

**Unsupervised Learning:** Learning from unlabeled data

**UX (User Experience):** Overall experience using product

**Version Control:** Tracking code changes (Git)

**Virtual Memory:** Abstraction hiding physical memory

**Virtualization:** Running multiple OSes on one machine

**VLSI:** Very Large Scale Integration (chip design)

**VR/AR:** Virtual/Augmented Reality

**Web Development:** Building websites/web apps

**WebGL:** Graphics in browsers

**Zero-Knowledge Proofs:** Proving something without revealing info

---

# How to Use This Map

## If you're just starting:
1. Start with Summary View to see the big picture
2. Focus on Programming Fundamentals first
3. Pick one domain that interests you (AI/ML, Systems, etc.)
4. Learn beginner topics in that domain
5. Build projects

## If you're experienced in one area:
1. Use Domain View to go deeper in your area
2. Use Stack View to understand adjacent areas
3. Branch out to related domains

## If you're planning a learning path:
1. Identify what you want to build
2. Look at what domains are involved
3. Use Stack View to see dependencies
4. Learn from bottom-up or top-down as makes sense

## If you're curious about a topic:
1. Use Topic Index for quick lookup
2. Find it in Domain View for details
3. See where it fits in Stack View

---

# Final Thoughts

This map shows the **breadth** of computer science. You don't need to know everything deeply. Most professionals go deep in 1-2 areas and have working knowledge of related areas.

**Key insight:** Everything is connected. The more you learn, the more connections you'll see. The stack view shows vertical connections (dependencies), but there are also horizontal connections (domains using each other).

**What should you learn?**
- Depends on what you want to build
- Start with fundamentals
- Go deep in areas you're passionate about
- Maintain breadth awareness so you know what's possible

**Remember:** This map shows what exists, not what you must learn. Use it as a reference, not a curriculum.