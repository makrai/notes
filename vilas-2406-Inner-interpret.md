Position: An Inner Interpretability Framework for AI
  Inspired by Lessons from Cognitive Neuroscience
Martina G. Vilas, Federico Adolfi, David Poeppel, Gemma Roig
ICML 2024 arXiv:2406.01352 [cs.AI]

* Inner Interpretability: uncovering the inner mechanisms of AI systems
* hE how to develop these mechanistic theories is still much debated
* issues that question its usefulness to advance the broader goals of AI
* similar issues have been grappled with [bírkóztak meg] in Cognitive Neurosci
* we draw the relevant connections and highlight lessons
* we propose a general conceptual framework
+ concrete methodological strategies (eg multilevel conceptual frameworks)
  for building mechanistic explanations in AI inner interpretability research

# 1. Introduction

* Inner Interpretability is an emerging subfield of Artificial Intelligence
  * Interpreting the internal mechanisms of these models in human-understandable
  * great interest for science, engineering, and safety (Räuker+ 2023)
* hE missing a conceptual framework that guides the development and analysis
  * proposals have been made on how to
    quantify the alignment of human-intelligible high-level theories
    with the internal operations of neural networks
    (eg causal abstraction approaches, see Geiger+ 2023),
  * a more general framework for developing, discussing, analyzing, and
    refining these high-level mechanistic explanations is still needed
  * The lack of such a conceptual framework has made this subfield vulnerable to
    critiques that question its usefulness to advance the broader goals of AI
* similar issues to cog neurosci
  * cog neurosci has extensively dealt with the same issues
  * see Lindsay & Bau, 2023, for more general links
* we, a position paper, explain the connections between
  issues in AI Inner Interpretability and those in Cognitive Neuroscience
  * we can take advantage of these links to derive lessons and
    concrete conceptual and methodological strategies to interpret AI systems

# 2 Inner Interpretability and current critiques directed at it

* understand the internal structural components, operations, and reprs of DNNs
  * name: inner interpretability (for a review see Räuker+ 2023)
  * A significant amount of work in this field is concerned with explaining
    how the inner mechanisms of these models give rise to their capabilities
  * differs from other lines of interpretability research where
    the behavior of the model is attributed to specific properties of
    the input or the training dataset (Bommasani+ 2021)
* eg characterize the model
  * components (eg Elhage+ 2021; Geva+ 2021; McDougall+ 2023; Olsson+ 2022)
  * functions (eg Merullo+ 2023b; Todd+ 2024)
  * algorithms (eg Zhong+ 2023)
  * activation sub-spaces (eg Burns+ 2022),
  * circuits (eg Conmy+ 2023; Lepori+ 2023), and
  * internal representations (eg Belrose+ 2023; Hernandez+ 2023) that have a
    causal effect on the output of the model
* motivated
  * safety and transparency in AI (Casper+ 2024)
    * predictability of model behavior (Bommasani+ 2021)
    * editing out harmful or incorrect representations and steer decisions
      (Hernandez+ 2023)
  * performance
    * efficiency improvements (Zhang+ 2023)
    * architectures (eg Akyürek+ 2024)
* hE Recent critiques of the field paint a more pessimistic picture
  * ? current methodological strategies will lead to any meaningful insights
  * research practices in use are likely to lead to a false sense of understand,
    which results in misleading or contradictory claims (Räuker+ 2023)
  * weak generalization to real-world problems or models
    (Doshi-Velez & Kim, 2017; Räuker+ 2023)
  * what it means to mechanistically understand a model (Krishnan, 2020)
    * lack of clarity regarding the overarching questions of the field
  * research guided by the availability of technology and heuristics
    (ie, a hardware-software lottery; Hooker, 2021)
* The outlined issues seem to arise from a lack of consensus on how to
  * build mechanistic explanations, and how to
  * evaluate and compare them through a common conceptual framework
  * need of an analysis of its research practices and a general framework
* we: these tools can be adapted from cog neurosci. Cog neurosci has
  * confronted many of the issues and
  * developed conceptual frameworks and methodological strategies

# 3 The issues, the parallels with cog neurosci, and how these have been tackled

* Cognitive Neuroscience and AI Inner Interpretability share similar
  goals, concepts, and methodology. Both fields
  * aim to uncover the mechanisms giving rise to the behavior of complex syss
  * what capacities these systems possess, how they are implemented, and
    how they can be described in a human-understandable way
* The difference between the two fields lies at the implementation level
  * Cognitive Neuroscience must grapple with opaque biological substrates
  * Inner Interpretability deals with a more accessible virtual substrate
* obstacles for explaining these systems, and ways to overcome them, are similar
* this section (3), we give some examples of these overlapping issues, namely,
  * issues with mechanistic explanations
  * levels of abstraction, and
  * bottom-up versus top-down approaches
* For each issue, we
  * show how it arises in Inner Interpretability and fuels critiques
  * explain how it played out and was tackled in Cognitive Neuroscience
    using multilevel conceptual frameworks (Marr & Poggio, 1976)
    and other methodological strategies that guide the development

## 3.1. Issues with mechanistic explanation

### 3.1.1 Incomplete mechanisms in Inner Interpretability

* Inner Interpretability is primarily concerned with uncovering
  the inner mechanisms of AI systems
  * classic notions:
  * entities, activities, and organizational features (spatial and temporal
    relationships) that interact to have a causal effect (Machamer+ 2000)
  * hE studies seem to equate mechanistic explanations solely with
    localizing model components that have a causal effect on behaviors
  * eg intervention methods such as ablation or activation patching,
    to find model components, such as neurons, sub-modules, and circuits, that
    have a causal link with the behavior (eg Meng+ 2022; Vig+ 2020)
    * hE mechanistic proposals in these studies contain gaps eg
  * eg a neuron with a causal effect on the behavior may be localized,
    hE its operation is left unspecified
  * eg a causally relevant circuit may be mapped,
    hE not decomposed into a sequence of entities performing activities
    (for good examples of such decomposition see Merullo+ 2023a; Wang+ 2022)
* Proposing incomplete mechanisms as explanations can lead to
  * a false sense of understanding (Craver, 2006)
  * mischaracterizing elements in the mechanism
  * eg Hase+ (2024)
    probing the mechanisms of factual recall has shown that
    localizing an entity that carries factual information in a GPT model (eg MLP
    middle layers) does not mean
    that intervening in the operations of this entity will lead to the intuitive
    outcome (effective editing of this factual information)
  * ie a post-hoc misspecification of the operation performed by the MLP layers,
    in the context of an incomplete mechanistic proposal
    * the proposal did not spell out step-by-step how the output was produced

### 3.1.2 Attempts at complete mechanisms in Cognitive Neuroscience

* Similarly to the field of Inner Interpretability
* many studies in Cognitive Neuroscience operate under
  a lenient definition of mechanistic explanation (Ross & Bassett, 2024)
  * eg findings showing
    a causal relationship between a neural component and a cognitive phenomenon,
    without providing a process description of how the outcome is produced
* long argued that this type of work is
  insufficient to build mechanistic explanations (Krakauer+ 2017)
* difficult to infer cognitive function from neural recordings (Poldrack, 2006)
* insufficiency of uncovering necessary and sufficient neural circuits
  for building mechanistic explanations (Gomez-Marin, 2017)
* multilevel analysis was introduced (Marr & Poggio, 1976, more in Sec 4;)
  * Multilevel explanations include
  * comprehensive functional characterizations of the behavior
    (what is the system doing and why)
  * algorithmic descriptions of how the function is computed
    (how the sys it doing it)
  * decomposition of the algorithms
    in a list of fine-grained and human-interpretable primitive operations and
    representations implemented in the neural substrate (see Fig. 1)
* A complete multilevel explanation results in a characterization of
  the relevant brain components, their activities and interactions,
  that implement the capacity of interest
* mutual constraints between levels provide an avenue to construct
  more complete mechanistic explanations in practice (Danks, 2013; Love, 2021)
  * results at one level can suggest what to look for at other levels
  * The higher levels provide a conceptual and formal structure that
    can guide the search for and characterization of neural mechanisms
    (Griffiths+ 2010; Krakauer+ 2017)
  * eg the location of circuits in the brain that are causally involved in
    speech processing has been known for a long time, but 2 was not until 1
    1. theoretically and empirically motivated computational steps were hypothed
    2. a better understanding of the functions of each of the neural structures
       composing the circuit was achieved (Hickok & Poeppel, 2007)
* In analogy to the factual recall example (3.1.1),
  if a theoretically motivated sequence of primitive representations and
  operations had been mapped to the uncovered circuit for factual recall,
  perhaps the role assigned to the MLP layers would have been more accurate and
  interventions would have produced the predicted result

## 3.2. Issues with levels of abstraction

### 3.1.3 Weak motivation for abstractions in Inner Interpretability

* Mechanisms can be explained at
  different levels of abstraction at the implementation level
  (eg neurons, circuits, modules, representational trajectories, fig 1 bottom)
  * Levels of abstraction !=
    * levels of physical organization (ie spatio-temporal scale), nor with the
    * levels of explanation of the multilevel framework
    * These are orthogonal (see Fig. 1, bottom)
  * ie complete explanations can be given at levels of abstraction that
    ignore various details at other levels
  * eg explanations of how LLMs can retrieve facts have been given at the level
    of sub-module operations, without referring to the neurons, layers, and
    non-linearities composing them (Chughtai+ 2023; Geva+ 2023)
  * some levels of abstraction may lead to explanations that are
    more human-intelligible and can be efficiently uncovered across model sizes
* In practice, abst level chosen not based on mechanistic principles
  but rather arbitrarily (eg based on previous studies),
  without examining their implications
  * Weak motivations for abstractions may block progress in understanding
  * eg some search at the level of neurons, based on previous empirical findings
    (Hernandez+ 2021)
  * hE relevant features may be encoded in superposition (Elhage+ 2022),
  * ie abstraction level = ‘directions in activation space’
  * microscopic levels of abstraction may not be computationally feasible
    in large models (Adolfi+ 2024; Zou+ 2023)

### 3.1.4 Attempts at choosing better abstractions in Cognitive Neuroscience

* Neurobio processes can also be characterized at different levels of abst
* the choice is consequential (Barack & Krakauer, 2021)
* mapping
  * The problem of choosing an appropriate level of abstraction has been
    discussed in cog neurosci in the context of a mapping problem
  * ie the basic parts of neurobiology (eg synapses, neurons, brain regions)
    must be mapped onto the basic operations and representations of human cognit
    (Poeppel, 2016). For this match to succeed,
    the right level of abstr for the basic parts of the brain must be discovered
* multilevel explanations (Marr & Poggio, 1976, see Section 3.1;)
  * the level of primitive operations and representations =
    depicting the set of cognitive ‘parts’
  * the implementation level encodes the set of neurobiological components
    (Poeppel, 2016)
  * The selection of primitive candidates is motivated by theories of
    cognitive functions that have been formally and empirically validated
  * choice also constrained by
    the type of operations that can be implemented in the brain
  * The reverse is also true:
    the decomposition into neural components at the implementation level is
    constrained by the list of plausible primitives
    * Therefore, the choice of abstraction
      both at the level of primitives and at the implementation level
      can be guided by the quality of
      the match it affords between neural and cognitive ‘parts’
  * eg segmentation operations were long hypothesized as
    computational primitives of speech recognition
    * To understand their implementation in the brain,
      cognitive neuroscientists found it useful to
      abstract away from neural circuit connectivity
      to focus instead on the level of oscillations of neuronal ensembles
      (Giraud & Poeppel, 2012; Poeppel & Assaneo, 2020)
    * This abstraction has led to productive research programs
* in Inner Interpretability, recent approaches adjust the level of abstraction
  of high-level theories (eg of the variables in causal models)
  to better align with empirical data (Geiger+ 2023)
  * More work is needed to also guide this abstraction at the implementat level

## 3.3. Issues with bottom-up versus top-down approaches

### Overoptimistic bottom-up approaches in Inner Interpretability

* top-down: mapping pre-defined and human-interpretable representations and
  operations to model components (Kim+ 2018; Meng+ 2022; Mu & Andreas, 2020)
  * can be misleading when assumptions are not well-tested (Bolukbasi+ 2021),
    since alternative mechanisms may lead to the same empirical observation
* a bottom-up approach named _mechanistic interpretability_ was introduced
  * The term _mechanistic interpretability_ may cause confusion, as
    both top-down and bottom-up research study mechanisms
  * ie “without a priori theories” (Olah, 2023)
  * decompose the network into the smallest elements possible,
    thoroughly investigate their functions and interactions
    by observing, perturbing, and describing them, and
    work upward to build abstractions from these foundations
    until their role in the behaviors of the model can be explained
    (Olah, 2023; Olsson+ 2022)
* hE, bottom-up approaches are not free of assumptions and,
  if left unexamined, these
  can lead to roadblocks, false understanding, and non-generalizable claims
  * a choice is being made regarding
    which neural component to analyze, at which level of abstraction,
    what conditions to perturb, which behaviors to analyze as responses, etc
  * heavily relies on the interpretations made by a human observer
* Automatic interpretability methods are not free of these assumptions either
  * The neurons-versus-directions example (3.2.1) illustrates
    the assumed levels of abstraction in automatic discovery methods
* inferences that do not scale up to the capacities and models of interest
  * vast space of research strategies without a priori theories,
  ~> bottom-up studies start by tackling small problems in small networks
    that are easily interpretable with available tools
  * hE the ultimate goals of understanding are related to the more complex syss
  * Most work assumes, without guarantees, that these research strategies will
    scale beyond toy problems and models

### Methodology-aware approaches in Cognitive Neuroscience

* Whether top-down or bottom-up approaches are more effective in mech explan
  * discussed in Cognitive Neuroscience since its origins (see appendix Fig 3)
  * Top-down approaches start by
    defining and decomposing the behavior of interest computationally
  * Algorithmic candidates for these computations can then be linked to neural
    processes (Krakauer+ 2017; Egan, 2018),
  * Bottom-up approaches
    first thoroughly describe and manipulate neural parts and activities, and
    then try to infer the cognitive capacity they implement
    (Buzsáki, 2020; Churchland & Sejnowski, 1999)
    * they were advanced in response to fears of being misled by inaccurat theos
* Radical bottom-up approaches have highlighted the benefits of carrying out
  comprehensive brain mapping efforts at the finest levels of detail
  * Sporns+ (2005) building the Human Connectome
  * expected to turn low-level descriptions of the brain
    into high-level explanations of cognitive abilities
  * idea: looking for regularities at the level of neural ‘stuff’ would
    reveal their underlying mechanistic organization
  * hE “overpromised and underdelivered” (Gomez-Marin, 2021)
* two reasons for this failure
  * there is rarely a one-to-one mapping between neural parts (eg circuits)
    and the algorithmic or functional descriptions of the cognitive capacities
    they implement (Gunaratne+ 2017)
  * bottom-up approaches are not free of assumptions
    * assumptions are needed to narrow down vast search spaces
      that cannot be explored exhaustively
    * The selection of neural parts and processes for investigation is
      necessarily based on such preconceptions
    * Candidate cognitive operations and representations are also selected
      based on explicit or implicit assumptions
* Cognitive Neuroscience has learned this lesson the hard way
  * radical top-down and bottom-up approaches
    (Buzsáki, 2020; Krakauer+ 2017; Niv, 2021)
  * many of the promises have been overstated on both sides (Gomez-Marin, 2021)
  * now clear that the simultaneous execution of combined approaches is necess,
    to discover their invariants and reach useful mechanistic explanations
    (Poeppel & Adolfi, 2020)
  * takes advantage of the
    mutual constraints between implementation and other levels of explanation
    (Fig 1, right) to arrive at consistent mechanistic theories
  * to reduce the impact of incorrect assumptions and theories,
    a variety of methodological strategies have been proposed
    to rigorously test the validity of these conjectures
  * how to apply these to the field of Inner Interpretability: the next section

# 4 how to apply the lessons from cog neurosci to inner interpretabilt

* a conceptual framework for Inner Interpretabil, and concrete method strategies
* Our running example will be factual recall, a frequently studied topic
  (Hernandez+ 2023; Meng+ 2022; Geva+ 2023; Chughtai+ 2023; Yu+ 2023)
* how the strategies we propose can be applied to study the inner mechanisms
  of language transformers that implement the capacity to recall facts

## 4.1 Building multilevel mechanistic explanations

* multilevel conceptual framework (Marr & Poggio, 1976) for better
  analyzing and comparing the performance of machine learning models
  (Hamrick & Mohamed, 2020)
* we show that a multilevel analysis of capacities also provides a useful
  conceptual structure to investigate their inner mechanisms
  * Each level offers a qualitatively different description of the mechanism
  * ie each level employs a specialized terminology and provides a different
    angle of analysis (see appendix C for a discussion on their separability)
  * A productive research program in Inner Interpretability makes use of
    mutual constraints across the levels to arrive at a complete mech explan
* Next, we explain how to
  * locate each level of explanations in inner interp projs, and how to
  * use mutual constraints between levels to converge on useful mech explanats

### 4.1.1 Computational Problems

* define and characterize the phenomena to be explained (Craver, 2006)
* In the framework of multilevel explanation (see Fig. 1),
  a systematic behavior of interest (eg factual recall) is selected and
  described at the computational level (Marr & Poggio, 1976)
  * A computational description gives
* a functional specification of the capacity underlying the observed behavior
   (ie, what the system is doing)
  * as an information-processing task where the system maps inputs to outputs
  * also formalizes the input and output domains, and
  * may specify additional properties or parameters of the mapping
    (Shagrir & Bechtel, 2017)
* The difference between observed behavior and underlying capacity is important
  * It is intuitive to
    observe some complex-looking model behavior (eg the classification of images
    of different animals using an abstract category such as ‘animal’) and
    infer an interesting capacity of the model (eg the ability to build rich
    representations that abstract away from particular animals such as cats or
    dogs)
  * hE the same behavior can be the consequence of diff underlying capacities
  * AI models can exploit ‘shortcuts’
    ~> often some of the true underlying capacities turn out to be uninteresting
  * eg1 cats and dogs can be distinguished from inanimate objects by
    * building abstract representations, but this may also be achieved by
    * exploiting contextual cues given by confounds in training datasets
  * eg2 Mitchell, 2021; Mitchell & Krakauer, 2023; Bowers+ 2022)
* eg3 factual recall, a
  * capacity intuitively described as the recall of truthful knowledge about
    entities in the world
    * eg fact: ‘Paris is the capital of France’, and the
    * retrieval of ‘Paris’ in response to the
      prompt ‘The capital of France is [—]’ is an example of factual recall
    * This intuitive verbal definition is insufficient to carry out an analysis
  * more precise, we can define factual recall as the capacity to
    recall an attribute (eg Paris) when prompted with a subject (eg France) and
    a relationship (eg capital), from a particular knowledge domain (eg pol geo)
  * formal definition of the capacity could be constructed as follows
    (to be refined iteratively)
    * Definition 4.1 (Facts and fact domains)
    * A fact is a 3-tuple F=(S,R,A)∈𝒟 , where
      S is a subject, R is a relation, A is an attribute, and
      𝒟={F1,F2,…,Fn} represents a fact domain
    * Incompleteness of a fact tuple is denoted with ⊥ in the correspondn compon
    * Definition 4.2 (Factual recall)
      * Computational problem: 𝒟-FactualRecall
      * Input: An incomplete fact tuple (Def. 4.1), FI=(S,R,⊥) corresponding to
        a complete fact F=(S,R,A)∈𝒟, where 𝒟 is a constant fact domain
      * Output: A completion FC of FI such that FC∈𝒟
* A computational level explanation should also specify
  why the behavior occurs in its specific context (Shagrir & Bechtel, 2017)
  * resource-rational analysis: Lieder & Griffiths (2020)
  * ie how environmental properties constrain and shape the function of the sys
  * fact recall: a context where the model is expected to deliver truthful info
    (eg a chatbot interacting with users) encourages the emergence of fact rec
* Computational-level descriptions can be tested both formally and empirically
  (see Fig. 1, top)
  * not all computational problems that can be written down describe capacities
    that are possible in practice: they may
    * be uncomputable or intractable (Wareham, 1998)
    * fall outside the expressive power of the AI architecture (Strobl+ 2023)
  * Overlooking this can lead to explanations that are
    inconsistent between levels
  * eg capacity that the model architecture cannot solve
    (Strobl, 2023; Strobl+ 2023)
    ~> inconsistency between computational and implementation levels. Indeed,
  * examining the functions that can be yielded by implementational properties,
    eg architectural design, optimization strategy, or initialization
* proposals at the computational level can be formally tested to determine if
  they are possible in the real world
  (Garey & Johnson, 1979; Downey & Fellows, 2013; Wareham, 1998)
  * eg using the formal tools of theoretical computer science
    under relevant constraints such as the model architecture
  * eg Behaviors of foundation models cannot be taken for granted,
    even for simple problems (Bommasani+ 2021)
* Established benchmarks, often named after capacities (“NLU”, “commonsense rea)
  do not always test these fully and might not address questions of interest
  (Mitchell & Krakauer, 2023)
* Customized benchmark datasets are needed to properly test computational-level
  proposals (Moskvichev+ 2023)

### 4.1.2 Algorithmic descriptions

* Multilevel explanations contain a description of the
  algorithms and data structures that implement the computational theory
  (Marr & Poggio, 1976)
  * a sequence of human-understandable steps that make the capacity possible
  * can also be provided in the form of causal models (Geiger+ 2023)
  * cannot be ascertained from the study of the capacity alone because
    a single capacity can be realized by different algorithms (Zhong+ 2023)
* eg The Attribute Extraction procedure (Algorithm 1) is a candidate algorithm
  for the computational problem 𝒟-FactualRecall (Def. 4.2),
  * inspired by Chughtai+ (2023)
  * a series of steps that extract attributes related to
    the subject and relationship entities included in a factual recall prompt
  * outputs the attribute that is
    highly associated to both the subject and relationship
  * starts from an incomplete fact tuple containing
    input representations, subject S and relation R
  * The AttributeBoost subroutine
    takes as input an element of the incomplete tuple, and
    outputs a vector whose components correspond to a pre-defined vocabulary,
    where the entries associated with attributes of the input are numerically
    boosted
  * The AttributeCombine step combines the boosted attribute vectors
  * AttributeMax then outputs the maximum-value attribute of the combined vecs

### 4.1.3 Primitive representations and operations

* primitive operations and representations (Marr & Poggio, 1976; Poeppel, 2016).
  * Primitives must be grounded theoretically, supported by abundant empirical
    evidence, and be realizable at the implementation level.
* should not be confused
  * Primitives, which can emerge through training (ie, post hoc), should not be
  * the basic components of model architectures that were programmed
    (eg single neurons, activation functions). It is possible that
  * certain post-hoc primitives can emerge consistently in distinct models as a
    result of similar inductive biases given, for example,
    * eg by architectures, training datasets, or learning rules.
* eg factual recall example,
  a primitive candidate for AttributeBoost is a key-value memory pair system
  (see Fig. 2). Generally, these systems are comprised of
  * a set of paired vectors called key and value, where
  * the key of a pair detects a pattern in the input (eg subject, relation, or
    their combination) and
  * the value outputs associated information (eg attributes).
  * Key-value systems emerge in transformer models
    across domains, models, tasks, and sub-modules
    (Geva+ 2021; Meng+ 2022; Vilas+ 2023). Moreover, their
  * the existence of k-v syss is also theoretically motivated (Sukhbaatar+ 2019)

### 4.1.4 Implementation

* For the implementation level, the network must be decomposed at a certain
  level of abstraction. These choices
* decomp level need not match those of the architecture design before training
    (Pylyshyn, 1978). The
* decomposition can be guided by the proposals at higher levels of explanation
  including the list of primitives.
* Exploratory work and the use of localization heuristics can also be used as
  * model parts that have a causal effect on the output
    may help constrain the possible primitive operations, by examining the
    computations that can be implemented by these components (Bechtel, 2007).
* eg steps
  * concept localization efforts can be used to determine
    where relevant information emerges, and subsequently
  * the function responsible for this emergence can be explored.
  * Upper levels can then be revised to accommodate these empirical discoveries.
* eg factual recall: key-value memory pair systems can
  both theoretically and practically be implemented by MLP or self-attention
  (Dar+ 2023; Geva+ 2021; Vilas+ 2023). Therefore,
  * these sub-modules are suitable candidates to describe the implementation of
    key-value system primitives (see Fig. 2).

## 4.2 Building hypotheses and conducting severe tests

* need for rigorous hypothesis-testing procedures in interpretability research
  (Leavitt & Morcos, 2020; Räuker+ 2023).
  * an increasing number of studies are adopting these practices, there is
  * hE room for improving how hypotheses are derived and empirically tested
    when evaluating mechanistic proposals. To begin with,
  * candidate hypotheses should be tightly linked to mechanistic conjectures.
  * eg factual recall, hypothesis could be:
    “extraction of subject attributes is conducted in subject tokens via
    key-value memory pair systems implemented by mid-layer MLP modules”.
  * This only tackles one element of the mechanism but in a realistic
  * experiment, hypotheses should be made about all components of the proposal.

* Concrete and falsifiable empirical predictions are derived from mech hypoths
  * eg factual recall, the following empirical predictions could be made:
    “one or more vectors in the first MLP parameter matrix will encode values
    that highly activate with subject tokens.
    The corresponding vectors of the second MLP matrix will produce
    distributional updates that promote attributes related to the subject.”
  * predictions should differ from those of a reasonable baseline condition. For
    * eg from those made about untrained models. Similarly, it is
  * important to assess whether any
    other plausible mechanism could produce the same empirical predictions and
  * Competing mechanistic proposals should have true potential for explaining
    (Wilson & Collins, 2019; see eg Zhong+ 2023)

* Hypotheses can be evaluated using severe tests (Mayo, 2018) of cog neurosci
  * introduced to cog neurosci to better evaluate how empirical practices and
    findings contribute to the assessment of models of human cognition
    (Aktunç, 2014; Bowers+ 2023). Concretely,
  * empirical observations and the methods used to evaluate them
    should have a high probability of falsifying a mechanistic proposal if it is
    incorrect.
  * can be extended to the field of AI (Bowers+ 2023). Inner interpretability
    researchers should ask themselves: if the hypothesized mechanism is absent,
  * examining eg whether they can falsify mechanistic hypotheses
    about a system whose design principles are known

## 4.3 Designing experiments

* input conditions that modulate the behavior of the model (Craver, 2006).
  * Certain environmental conditions can precipitate [kirobbant] a behavior,
    inhibit it (Hardcastle & Hardcastle, 2015, eg failure modes, see), or
    modulate it.
  * Experiments can mimic these conditions and evaluate
    whether hypothesized mechanisms effectively account for the modulation of
* Failure to provide adequate explanations and predictions
  suggests missing or erroneous elements in mechanistic proposals. As an
  * eg LLM may fail to retrieve a fact because
    it was not available in the training set and thus not learned, or because
    the prompt was constructed in a way that led to failures (Jiang+ 2020)
    * the mechanisms behind these failures are different, and
      mechanistic proposals should be able to differentiate them.

* explain behavior under naturalistic conditions. For example,
  * during deployment prompts are more variable than those of controlled exper.
  * explain the manifestation of the capacity in these naturalistic settings.

## 4.4 Testing invariances

* Some of the conditions are explicit in the computational description. For
  * eg input subdomains.
  * factual recall: fact subdomains (eg geography, politics, literature).
  * nL the focus is to be kept on discovering the invariants, since these
    capacities are hypothesized to be manifestations of
    a more general capability of the system.
* Other invariant conditions are left implicit in the computational explanation.
  * eg which kind of models are expected to implement the capacity is often left
  * narrower or broader classes of models (eg GPT-3, LLMs, Transformers).
  * invar to initialization and hyperparameter values (Zhong+ 2023)
    * these often affect the inner workings of models
  * invar when scaled up. Whether mechanistic proposals can scale to describe
    * formal analyses (Arora & Barak, 2009).

## 4.5 Refining mechanistic proposals and conceptual frameworks

* When a change to one of the levels of explanation is made,
  all other levels need to be iteratively revised
  by imposing mutual constraints.
* mechanistic proposals do not have to be complete to be tested or to be useful
* Mechanistic sketches (ie explanations that contain gaps), i
  can point to productive avenues for research (Bechtel, 2007; Craver, 2006),
  * with their role in more comprehensive explanations is on the horizon.
  * eg mechanistic proposals of factual recall in Inner Interpretability
    have been increasingly refined and filled in: a productive line of work.

* continuously revisit the utility of 
  the adapted conceptual framework and methodological strategies 
  for guiding the development of mechanistic explanations. 
  * Newer reappraisals of the multilevel framework, and how it is adapted to
    Inner Interpretability research, may lead to the formulation of better
    mechanistic explanations. For example, it has recently been suggested that
  * separate levels should be added to the multilevel framework to describe 
    how intelligent systems learn, and 
    how such learning is the product of evolution (Poggio, 2012). However,
  * hE the learning constraints/goals 
    and the conceptualization of evolution processes in biological systems
    cannot be easily extrapolated to that of artificial systems. Future work.

# 5 how to better integrate past and future studies and address critiques



* This framework can be used to examine the mechanisms of AI models 
  regardless of the complexity of their architecture, training data, or task
  * Studies probing more complex systems and capacities may especially benefit,
    as we abstract from irrelevant implementational details and 
    we are generalizable to a variety of controlled and naturalistic contexts.

## Situating previous studies

* Studies in Inner Interpretability used to appear hard to reconcile 
  given their rationale and methods 
  * now have a coherent relationship in the multilevel framework proposed here.
* some work can be understood as providing 
  * algorithmic-level descriptions
    * how they are realized at the implementation level 
      (Chughtai+ 2023; Merullo+ 2023a; Wang+ 2022; Zhong+ 2023). Similarly,
  * causal abstraction and structural equation modeling have
  * evaluate how algorithmic descriptions fit the empirical data acquired at
    the implementation level 
    (Beckers & Halpern, 2019; Chalupka+ 2017; Geiger+ 2023; Rubenstein+ 2017)
  * primitive operations and representations across domains, architectures, and
    sub-modules (Geva+ 2021; Olsson+ 2022; Vilas+ 2023). Still, another body of
  * heuristics for localization of causally relevant components at the imp level
    via automated circuit- and feature-finding procedures 
    (Burns+ 2022; Conmy+ 2023; Gurnee+ 2023)

## Identifying research gap and productive research avenues

* Future directions derive directly from the aspects of the framework that are
  * formalizing capacities and theoretically analyzing their computatl viability
  * understanding of the assumptions of common inner interpretability methods is
  * mechanistic sketches that span all four levels of the explanation are

* how a new research domain could be studied, or make it easy to 
  * locate gaps in some less-studied lines of research. For example, it can be
  * eg aspects for improvement in studies probing the formation of abstract
    representations in neural networks. As explained in section 4.1.1, instead
    of providing descriptions of behaviors, future work could focus on
    formalizing capacities and 
    later determining with theoretical and empirical work 
    the behaviors that would be adequate reflections of them in a variety of
    scenarios. 
    At the algorithmic level, Inner Interpretability studies have traditionally
    analyzed 
    at which stages of the model hierarchy abstract representations emerge
    (Ilin+ 2017). However, 
    hE ? sequence of algorithmic steps that build these abstract representations
* ? differ
  * the primitives put in use to form abstract representations differ from those
  * primitives of more concrete concepts, 
    as suggested by research in Cognitive Neuroscience. 
  * At the implementation level, no studies have probed 
    the right abstraction level or distributive nature 
    of the model components supporting abstract representations.

## Addressing criticisms. This framework offers guidance on how to addresses

* critiques arguing that the field 
  * lack of consensus and clarity on 
    what a mechanistic understanding of a system is and how to build it.
  * limited applicability to practical problems or realistic models, this work
    * we shift the focus to studying well-defined capacities 
      that link to real-world applications, and 
    * we provide concrete strategies to do so. In addition, 
* building a false sense of understanding and making misleading claims, by (i)
  * this framework helps avoid by
    * encouraging a more comprehensive characterization of model capacities 
      via multilevel analysis, inter-level constraints, and converging lines of
      evidence, 
    * emphasizing the use of methods involving severe tests 
      to yield robust findings with assumption-aware interpretations.

# Impact statement

* The framework can be used to research the safety of the internal mechanisms of
  * the computational level can facilitate the fine-grained formalization and
    evaluation of the set of capacities (not behaviors) that the system should,
    or should not, possess according to the safety standards. 
  * The algorithmic level encourages spelling out and investigating 
    if the algorithms that the system deploys are acceptable and guarantee safe
    behaviors of the model. In turn, 
  * the primitives and implementation levels call for research on 
    * how fragile the uncovered mechanisms are, and 
    * how they can be edited for safety reasons.
* effective inner interpretability techniques should ultimately be useful to
  make systems safer to interact with, and more energy-efficient.
* hE, other lines of work are more urgent/well-documented than Inner Interpretab
  * training data curation problems (Birhane+ 2024) and fostering responsible
  * carbon emissions (Luccioni & Hernandez-Garcia, 2023; Luccioni+ 2023) are
  * the benefits of inner interpretability in this context are more speculative
