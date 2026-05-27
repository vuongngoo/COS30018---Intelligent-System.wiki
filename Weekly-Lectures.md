

***

# Week 3

### 1. Introduction to MAS (Multiagent System)
**Rather than waiting for strict inputs for every transaction, MAS actively:**
* _COMMUNICATE_ with other distributed systems
* _INTERACT_ with their digital environment
* _COORDINATE_ operational processes
* _COOPERATE_ to solve shared problems
* _COMPETE_ against other systems when resource constraints arise

**Definition:** MAS is a computing environment that consists of a number of distinct agents that interact with one another

**Two Key Engineering Problems**

_Problem 1: Agent Design (The Micro Perspective)_
* Focus: Building the individual unit
* Objective: How do we construct software agents that are capable of independent, autonomous action so that they can successfully execute the specific tasks we delegate to them?

_Problem 2: Society Design (The Macro Perspective)_
* Focus: Building the collective framework
* Objective: How do we design an environment where agents can effectively interact (cooperate / coordinate / negotiate) with one another to achieve those delegated tasks?

(This problem becomes uniquely difficult because system engineers CANNOT assume that other agents share the same interests or goals)

### 2. Agent Communication
Agent communication languages are largely inspired by **Speech Act Theory**, which views language pragmatically as actions intended to satisfy goals or change the state of the world

**Components**: A speech act consists of a Performative verb (An explicit tag indicating the communicative intent or type of action being taken) and Propositional content (The raw, underlying data or statement regarding the state of the world)
* Performative = Request + Content = "the door is closed" --> Speech Act: "Please close the door"
* Performative = Inform + Content = "the door is closed" --> Speech Act: "The door is closed!"
* Performative = Inquire + Content = "the door is closed" --> Speech Act: "Is the door closed?"

**Types of Speech Act**:
* Representatives: Informing
* Directives: Getting the hearer to do something
* Commissive: Committing to an action
* Expressives: Expressing mental state
* Declarations: Like declaring wars, christing, ...

**Plan-based Semantic**: Defined using pre-conditions and post-conditions

(To request, the sender must BELIEVE the hearer is capable of doing the action and the post-condition MAKES the hearer aware of the sender's desire)

**Example: Semantics for a Request: Request (s: speaker, h: hearer, a: action)**

**Pre-conditions**: What must be true before the speech act can be rationally executed:
* s believe h can do a (You don't ask someone to do something unless you think they believe they can do it)
* s believe h believe h can do a (You don't ask someone unless you think they believe they can do it)
* s believe s want a (You don't ask someone for something unless you actually want it)

**Post-conditions**: The precise effect the speech act has on the state of the world:
* h believe s believe s want a (The immediate result is simply making the hearer aware of the speaker's internal desire)

**Agent Communication Languages (ACLs)**
**KQML (Knowledge Query and Manipulation Language)**
The Outer Language (KQML): Defines the envelope and the acceptable "communicative verbs" or performatives. (like ask-if, perform, tell and reply)

The Inner Language (KIF - Knowledge Interchange Format): The language explicitly reserved for expressing the actual semantic message content inside the envelope. KIF is used to formally state:
* Properties of things (`scalar 17 Celsius`)
* Relationships between domain items (`and (man) (not(married))`)
* General domain truths: Rules applied to entire groups

The role of Ontologies: For agents to understand the content inside a KIF payload, they must agree on a common set of definitions. A formal specification of this set of terms is an ONTOLOGY. Tools like Ontolingua are widely used to build these shared vocabularies.

**FIPA-ACL (Foundation for Intelligent Physical Agents)**

While structurally quite similar to KQML, it introduces stricter classifications. Example:

( inform

:sender agent1

:receiver agent2

:content (price good200 150)

:language sl

:ontology hpl-auction

)

### 3. Agent Interactions
To prevent chaotic or irrational exchanges, multi-agent systems rely on IPs (Interaction Protocols)

Interaction Protocols act as the formal behavioral rules of procedure for an ongoing conversation. They explicitly specify:
* The permissible agent ROLES allowed to participate in the specific interaction
* The exact SEQUENCE of message exchanges permitted between those defined agent roles
* The logical CONSTRAINTS placed on the content of the messages being exchanged at any given stage of the conversation

**CNP (Contract Net Protocol)**
This structures the interaction into 5 distinct pages:

* **Recognition**: An individual agent (which will become the "Manager" or "Task Owner") recognizes internally that it has a problem it cannot or prefers not to solve in isolation. This structural bottleneck typically happens because the agent fundamentally lacks the standalone capability or local data to solve the problem or it would prefer to delegate the task to optimize overall solution quality, satisfy strict deadline constraints or bypass local resource limits

* **Announcement**: The task-owning agent packages the problem and broadcasts a formal TASK ANNOUNCEMENT across the network to other agents. To allow receiving agents to evaluate the job properly, this announcement must explicitly encode a clear. structured description of the task, any operational constraints and essential meta-task parameters (like strict time window stating)

* **Bidding**: Upon receiving the broadcasted announcement, surrounding agents evaluate the parameters to decide whether they want to submit a formal TENDER (bid) for the task. Their internal decision-making process weighs several key factors like the capability of expediting the task, the ability to meet the relevant quality constraints and deadline milestones and the internal price margins or resource costs to perform the action

* **Awarding and Expediting**: The manager agent collects all incoming tenders, evaluates them against its own utility metrics and decides which contractor agent to award the job to. The outcome of this evaluation is immediately communicated directly to the winning agent as a contract reward. Crucially, the losing agents are also formally notified of their rejection so they can free up their resources. The successful contractor agent then officially expedites the task

* **Sub-Contracting (The Recursive Layer)**: The presentation notes that the process does not necessarily stop at a single tier. As the successful contractor agent attempts to expedite the macro-task, it may discover that it needs to break down the problem down further. This realization can trigger a recursive layer of new manager-contractor relationships, where the contractor spins out its own CNP to sub-contract sub-tasks to other agents in the network

*Methodologies for Designing IP*

*The Top-Down Approach*

* Mechanism: IP specifications are explicitly defined, standardized and made publicly available to developers
* Implementation: The agent designer looks at these public specifications and hard-codes or configures their agent to explicitly play a specific role within that rigid protocol framework
* Primary Benefit: It guarantees that completely separate, heterogeneous agents can immediately engage in highly meaningful, predictable conversations out-of-the-box, purely by following the pre-defined IP ruleset

*The Bottom-Up Approach*

* Mechanism: The agent designer completely avoids pre-defining or hard-coding conversational sequences. Instead, they focus on making the individual agents highly intelligent and deeply "aware" of the formal semantic meanings of the messages, as well as their own internal goals, beliefs and mental attitudes
* Implementation: The agents rely on their internal AI planning processes. As they autonomously choose actions to satisfy their goals, formal interaction protocols arise spontaneously from the collective choices and logical interplay of the agents' distinct behaviors

*Standard FIPA (Foundation for Intelligent Physical Agents) IPs*

* FIPA Request IP: A clean, foundational sequence allowing 1 agent to explicitly request another to perform a certain action. The protocol diagrams show a structured sequence: the Initiator sends a REQUEST, the Participant must respond by either executing a REFUSE or an AGREE. If it agrees, it subsequently follows up with a FAILURE, an INFORM-DONE or an INFORM-RESULT message string

