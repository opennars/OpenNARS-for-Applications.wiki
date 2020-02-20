Welcome to the OpenNARS-for-Applications wiki!

**System overview:**

![image](https://user-images.githubusercontent.com/10548679/74940850-fb7d4e00-53e9-11ea-857b-cdee8b09ffbe.png)

**Sensory Channels:**

The system allows for sensory input from multiple modalities. Each sensory channel essentially converts sensory signals to Narsese. Dependent on the nature of the modality, its internals may vary. As an example for application purposes, a Vision Channel could consist of a Multi-Class Multi-Object Tracking for the detection and tracking of instances and their type, and an encoder which converts the output into: The instances which were detected in the current moment, their type, visual properties, and spatial relationships among the instances.

**FIFO Sequencer:**

The Sequencer is responsible for multi-modal integration. It mines for Spatial-Temporal patterns (compound events) among the events coming from the sensory channels, which it does by building both sequences and parallel conjunctions, dependent on their temporal distance.

**Cycling Events queue:**

The global attention buffer of the system. It maintains a fixed capacity: items are ranked according to priority, and when a new item enters, the lowest priority item is evicted.
For selection, the highest-priority items are retrieved, both for semantic inference and sensorimotor inference, which results are going back into the cycling events queue after they went through concept memory.

**Sensorimotor Inference:**

This component is responsible for temporal and procedural reasoning, it uses NAL 6-8

- Formation and strenghtening of implication links between concepts, driven both by input sequences and derived events.
- Prediction of new events based on input and derived events, via implication links.
- Efficient subgoaling via implication links.
- Execution of decisions when a subgoal exceeds decision threshold.

**Semantic Inference:**

All declarative reasoning NAL1-6 happens here. 

As Inheritance can be seen as a way to describe objects in a universe of discouse, the related inference helps the system to categorize events, and to refine these categorizations with further experience. Ultimately this component also allows the system to learn and use arbitrary relations, to interpret situations in richer ways and find crucial commonalities and differences between all sorts of things. Also, due to the descriptive power of NAL and its experience-grounded semantics, semi-natural communication with the system becomes possible, and high-level knowledge can directly be communicated. This is even the case when the meaning of some terms is not yet clear to the system and needs to be enriched to become more useful.

**Concept Memory:**

All events, both input and derived, if they were selected from the cycling events queue and weren't evicted there, arrive at this block. This block creates a concept node for each Inheritance statement, or activates it with the event priority if it already exists. Also it performs revision of knowledge in the individual statement's concept. Additionally, it holds the implications which were formed by the sensorimotor component, which manifest as implication links between concepts. The activation of concepts allows the system's inference to be contextual: only the beliefs of the highest priority concepts which share a common term with the from the cycling event's queue selected event, or are temporally related through an implication link, will be retrieved for inference from this block.
And the inference results produced (both coming from semantic and sensorimotor inference), will be assigned a priority by this block which takes the belief's concepts priority into account (context), the truth of the conclusion (truth), the priority of the event which triggered the inference (Priority_child < Priority_parent), and the complexity of the result.



