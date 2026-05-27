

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

