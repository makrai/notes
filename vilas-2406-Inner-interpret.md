Position: An Inner Interpretability Framework for AI
  Inspired by Lessons from Cognitive Neuroscience
Martina G. Vilas, Federico Adolfi, David Poeppel, Gemma Roig
ICML 2024 arXiv:2406.01352 [cs.AI]

* Inner Interpretability is a promising emerging field
  tasked with uncovering the inner mechanisms of AI systems, though
  * hE how to develop these mechanistic theories is still much debated.
  * issues that question its usefulness to advance the broader goals of AI.
  * similar issues have been grappled with [bírkóztak] in Cognitive Neurosci.
  * we draw the relevant connections and highlight lessons that can be
  * we propose a general conceptual framework and give
  + concrete methodological strategies (eg multilevel conceptual frameworks)
    for building mechanistic explanations in AI inner interpretability research.

# 1. Introduction

* Inner Interpretability is an emerging subfield of Artificial Intelligence
  * Interpreting the internal mechanisms of these models in human-understandable
  * great interest for scientific, engineering, and safety (Räuker+ 2023)
* hE missing a conceptual framework that guides the development and analysis of
  * proposals have been made on how to
    quantify the alignment of human-intelligible high-level theories
    with the internal operations of neural networks
    (eg causal abstraction approaches, see Geiger+ 2023),
  * a more general framework for developing, discussing, analyzing, and
    refining these high-level mechanistic explanations is still needed.
  * The lack of such a conceptual framework has made this subfield vulnerable to
    critiques that question its usefulness to advance the broader goals of AI.
* similar issues to cog neurosci
  * a field that has extensively dealt with the same issues
  * see Lindsay & Bau, 2023, for more general links). In this
* we, a position paper, explain the connections between issues
  in AI Inner Interpretability and those in Cognitive Neuroscience, and we
  * we can take advantage of these links to derive lessons and concrete
    conceptual and methodological strategies to interpret AI systems mechanistcl

# 2 Inner Interpretability and current critiques directed at it.

* understand the internal structural components, operations, and reprs of DNNs
  * name: inner interpretability (for a review see Räuker+ 2023).
  * A significant amount of work in this field is concerned with explaining
    how the inner mechanisms of these models give rise to their capabilities 1 .
  * This differs from other lines of interpretability research where the
    behavior of the model is attributed to specific properties of
    the input or the training dataset (Bommasani+ 2021)
* eg characterize the model
  * components (eg Elhage+ 2021; Geva+ 2021; McDougall+ 2023; Olsson+ 2022)
  * functions (eg Merullo+ 2023b; Todd+ 2024)
  * algorithms (eg Zhong+ 2023)
  * activation sub-spaces (eg Burns+ 2022),
  * circuits (eg Conmy+ 2023; Lepori+ 2023), and
  * internal representations (eg Belrose+ 2023; Hernandez+ 2023) that have a
    causal effect on the output of the model.
* motivated,
  * safety and transparency in AI (Casper+ 2024). Mechanistic
    explanations may, for example, improve the
    * predictability of model behavior (Bommasani+ 2021), and enable
    * editing out harmful or incorrect representations and steer decisions
      (Hernandez+ 2023). On the other hand, the field could help improve aspects
  * performance. For instance, mechanistic discoveries can lead to
    * efficiency improvements (Zhang+ 2023), or the development of better
    * architectures (eg Akyürek+ 2024).
* hE Recent critiques of the field, however, paint a more pessimistic picture.
  * ? current methodological strategies will lead to any meaningful insights.
  * research practices in use are likely to lead to a false sense of understand,
    which results in misleading or contradictory claims (Räuker+ 2023). It
  * weak generalization to real-world problems or models (Doshi-Velez & Kim,
    2017; Räuker+ 2023). More importantly, there seems to be a
  * lack of clarity regarding the overarching questions of the field (Krishnan,
    2020), and what it means to mechanistically understand a model.
  * heightened risk of letting the choice of research questions be guided by the
    availability of technology and heuristics
    (ie, a hardware-software lottery; Hooker, 2021)
* The outlined issues seem to arise from a lack of consensus on how to
  * build mechanistic explanations, and how to
  * evaluate and compare them through a common conceptual framework. The field
  * need of an analysis of its research practices and a general framework to
* we: these tools can be adapted from the Cognitive Neuroscience field. The
  * cog neurosci has confronted many of the issues that give rise to the
  * cog neurosci has developed conceptual frameworks and methodological strategs

# 3 The issues, the parallels with cog neurosci, and how these have been tackled

* Cognitive Neuroscience and AI Inner Interpretability share similar
  goals, concepts, and methodology. Both fields
  * aim to uncover the mechanisms giving rise to the behavior of complex syss.
  * what capacities these systems possess, how they are implemented, and
    how they can be described in a human-understandable way.
* The difference between the two fields lies at the implementation level
  * Cognitive Neuroscience must grapple with opaque biological substrates (eg)
  * Inner Interpretability deals with the more accessible virtual substrate of
* obstacles for explaining these systems, and ways to overcome them, are similar
* this section, we give some examples of these overlapping issues, namely,
  issues with mechanistic explanations, levels of abstraction, and bottom-up
  versus top-down approaches.
* For each issue, we
  * show how it arises in Inner Interpretability and fuels critiques of the
  * explain how it played out and was tackled in Cognitive Neuroscience
    using multilevel conceptual frameworks (Marr & Poggio, 1976) and other
    methodological strategies that guide the development of mechanistic

## 3.1. Issues with mechanistic explanation

### Incomplete mechanisms in Inner Interpretability.

* Inner Interpretability is primarily concerned with uncovering
  the inner mechanisms of AI systems.
  A classic notion of mechanistic explanation is an account of the relevant
  *  entities, activities, and organizational features (spatial and temporal
    relationships) that interact to have a causal effect (Machamer+ 2000)
  * hE studies seem to equate mechanistic explanations solely with
    localizing model components that have a causal effect on behaviors of
  * eg intervention methods such as ablation or activation patching,
    to find model components, such as neurons, sub-modules, and circuits, that
    have a causal link with the behavior (eg Meng+ 2022; Vig+ 2020).
    * hE mechanistic proposals in these studies contain gaps and are thus
      incomplete. For instance,
  * eg a neuron with a causal effect on the behavior may be localized, but
    hE its operation is left unspecified. Or
  * eg a causally relevant circuit may be mapped, but it is
    hE not decomposed into a sequence of entities performing activities
    (for good examples of such decomposition see Merullo+ 2023a; Wang+ 2022)
* Proposing incomplete mechanisms as explanations can lead to
  * a false sense of understanding (Craver, 2006), and can easily result in
  * mischaracterizing elements in the mechanism. For example, a recent study
  * eg Hase+ (2024)
    probing the mechanisms of factual recall has shown that
    localizing an entity that carries factual information in a GPT model (eg MLP
    middle layers) does not mean
    that intervening in the operations of this entity will lead to the intuitive
    outcome: effective editing of this factual information . This could be the
  * ie a post-hoc misspecification of the operation performed by the MLP layers,
    in the context of an incomplete mechanistic proposal that did not spell out
    step-by-step how the output was produced.

### Attempts at complete mechanisms in Cognitive Neuroscience.

Similarly to the field of Inner Interpretability, a significant number of
* many studies in Cognitive Neuroscience operate under a lenient definition of
  mechanistic explanation (Ross & Bassett, 2024). The term is often used to
  * eg findings showing a causal relationship between a neural component and a
    cognitive phenomenon, without providing a process description of how the
    outcome is produced.
* long argued that this type of work is insufficient to build mechanistic
  explanations (Krakauer+ 2017). For instance, previous studies have shown
* difficulty of inferring cognitive function from neural recordings (Poldrack,
  2006), and the
* insufficiency of uncovering necessary and sufficient neural circuits
  for building mechanistic explanations (Gomez-Marin, 2017).
* multilevel analysis was introduced (Marr & Poggio, 1976, more in Sec 4;).
  * Multilevel explanations include
  * comprehensive functional characterizations of the behavior
    (what is the system doing and why)
  * algorithmic descriptions of how the function is computed
    (how the sys it doing it)
  * decomposition of the algorithms
    in a list of fine-grained and human-interpretable primitive operations and
    representations implemented in the neural substrate (see Fig. 1).
* A complete multilevel explanation results in a characterization of
  the relevant brain components, their activities and interactions,
  that implement the capacity of interest.
* mutual constraints between levels provide an avenue to construct
  more complete mechanistic explanations in practice (Danks, 2013; Love, 2021).
  * results at one level can suggest what to look for at other levels.
  * The higher levels provide a conceptual and formal structure that
    can guide the search for and characterization of neural mechanisms
    (Griffiths+ 2010; Krakauer+ 2017). For example,
  * eg the location of circuits in the brain that are causally involved in
    speech processing has been known for a long time, but 2 was not until 1
    1. theoretically and empirically motivated computational steps were hypothed
    2. a better understanding of the functions of each of the neural structures
       composing the circuit was achieved (Hickok & Poeppel, 2007).
* In analogy to the factual recall example (3.1.1),
  if a theoretically motivated sequence of primitive representations and
  operations had been mapped to the uncovered circuit for factual recall,
  perhaps the role assigned to the MLP layers would have been more accurate and
  interventions would have produced the predicted result.

## 3.2. Issues with levels of abstraction

### Weak motivation for abstractions in Inner Interpretability.

* Mechanisms can be explained at
  different levels of abstraction at the implementation level
  (eg neurons, circuits, modules, representational trajectories, fig 1 bottom)
  * Levels of abstraction !=
    * levels of physical organization (ie spatio-temporal scale), nor with the
    * levels of explanation of the multilevel framework.
    * These are orthogonal.  ; see Fig. 1, bottom). That is,
  * ie complete explanations can be given at levels of abstraction that ignore
    various details at other levels.
  * eg explanations of how LLMs can retrieve facts have been given at the level
    of sub-module operations, without referring to the neurons, layers, and
    non-linearities composing them (Chughtai+ 2023; Geva+ 2023).  Importantly,
  * some levels of abstraction may lead to explanations that are
    more human-intelligible and can be efficiently uncovered across model sizes.
* In practice, abst level chosen not based on mechanistic principles
  but rather arbitrarily (eg based on previous studies),
  without examining their implications.
  * Weak motivations for abstractions may block progress in building a robust
    understanding of the behavior. For example,
  * eg some search at the level of neurons, based on previous empirical findings
    (Hernandez+ 2021). However, recent studies suggest that
  * hE relevant features may be encoded in superposition (Elhage+ 2022),
    * ie abstraction level = ‘directions in activation space’. In addition, it
  * microscopic levels of abstraction may not be computationally feasible in
    large models (Adolfi+ 2024; Zou+ 2023).

### Attempts at choosing better abstractions in Cognitive Neuroscience.

Neurobiological processes can also be characterized at different levels of abstr
* the choice is consequential (Barack & Krakauer, 2021).
* mapping
  * The problem of choosing an appropriate level of abstraction has been
    discussed in cog neurosci in the context of a mapping problem: to build
  * ie the basic parts of neurobiology (eg synapses, neurons, brain regions)
    must be mapped onto the basic operations and representations of human cognit
    (Poeppel, 2016). For this match to succeed,
    the right level of abstr for the basic parts of the brain must be discovered
* multilevel explanations (Marr & Poggio, 1976, see Section 3.1;):
  * the level of primitive operations and representations =
    depicting the set of cognitive ‘parts’, while
  * the implementation level encodes the set of neurobiological components
    (Poeppel, 2016).
  * The selection of primitive candidates is motivated by theories of
    cognitive functions that have been formally and empirically validated. But
  * choice also constrained by the type of operations that can be implemented in
    the brain.
  * The reverse is also true:
    the decomposition into neural components at the implementation level is
    constrained by the list of plausible primitives.
    Therefore, the choice of abstraction
    both at the level of primitives and at the implementation level
    can be guided by the quality of
    the match it affords between neural and cognitive ‘parts’. For instance,
  * eg segmentation operations were long hypothesized as
    computational primitives of speech recognition.
    * To understand their implementation in the brain,
      cognitive neuroscientists found it useful to
      abstract away from neural circuit connectivity
      to focus instead on the level of oscillations of neuronal ensembles
      (Giraud & Poeppel, 2012; Poeppel & Assaneo, 2020)
    * This abstraction has led to productive research programs.
* Comparably, in Inner Interpretability, some recent approaches have
  proposed to adjust the level of abstraction
  of high-level theories (eg of the variables in causal models)
  to better align with empirical data (Geiger+ 2023).
  * More work is needed to also guide this abstraction at the implementat level

## 3.3. Issues with bottom-up versus top-down approaches

### Overoptimistic bottom-up approaches in Inner Interpretability. A frequent

* top-down: mapping pre-defined and human-interpretable representations and
  operations to model components (Kim+ 2018; Meng+ 2022; Mu & Andreas, 2020)
  * can be misleading when assumptions are not well-tested (Bolukbasi+ 2021),
    since alternative mechanisms may lead to the same empirical observation. As
* a bottom-up approach named mechanistic interpretability was introduced to
  * The term mechanistic interpretability may cause confusion, as both top-down
    and bottom-up research study mechanisms.
  * ie “without a priori theories” (Olah, 2023). They propose to
  * decompose the network into the smallest elements possible,
    thoroughly investigate their functions and interactions
    by observing, perturbing, and describing them, and
    work upward to build abstractions from these foundations
    until their role in the behaviors of the model can be explained
    (Olah, 2023; Olsson+ 2022)
* hE, bottom-up approaches are not free of assumptions and,
  if left unexamined, these
  can lead to roadblocks, false understanding, and non-generalizable claims. On
  * a choice is being made regarding
    which neural component to analyze, at which level of abstraction,
    what conditions to perturb, which behaviors to analyze as responses, etc. In
  * heavily relies on the interpretations made by a human observer.
* Automatic interpretability methods are not free of these assumptions either.
  The neurons-versus-directions example (3.2.1) illustrates the assumed levels
  of abstraction in automatic discovery methods.
* inferences that do not scale up to the capacities and models of interest that
  * vast space of research strategies without a priori theories,
  ~> bottom-up studies start by tackling small problems in small networks
  that are easily interpretable with available tools. However,
  * hE the ultimate goals of understanding are related to the more complex
    capacities of large AI systems.
  * Most work assumes, without guarantees, that these research strategies will
    eventually scale beyond toy problems and models.

### Methodology-aware approaches in Cognitive Neuroscience.

* Whether top-down or bottom-up approaches are more effective in mech explan
  discussed in Cognitive Neuroscience since its origins (see appendix Fig.  3).
  * Top-down approaches start by defining and decomposing the behavior of
    interest computationally.
  * Algorithmic candidates for these computations can then be linked to neural
    processes (Krakauer+ 2017; Egan, 2018),
  * Bottom-up approaches
    first thoroughly describe and manipulate neural parts and activities, and
    then try to infer the cognitive capacity they implement
    (Buzsáki, 2020; Churchland & Sejnowski, 1999)
    * they were advanced in response to fears of being misled by inaccurat theos
* Radical bottom-up approaches have highlighted the benefits of carrying out
  comprehensive brain mapping efforts at the finest levels of detail (
  * Sporns+ 2005 building the Human Connectome
  * expected to turn low-level descriptions of the brain
    into high-level explanations of cognitive abilities. The idea was that
  * looking for regularities at the level of neural ‘stuff’ would eventually
    reveal their underlying mechanistic organization. However, these approaches
  * hE “overpromised and underdelivered” (Gomez-Marin, 2021).
* two reasons for this failure. First,
  * there is rarely a one-to-one mapping between neural parts (e.g. circuits)
    and the algorithmic or functional descriptions of the cognitive capacities
    they implement (Gunaratne+ 2017). Second,
  * bottom-up approaches are not free of assumptions. These are needed to
    narrow down vast search spaces that cannot be explored exhaustively.
    * The selection of neural parts and processes for investigation is
      necessarily based on such preconceptions.
      Candidate cognitive operations and representations are also selected for
      exploration based on explicit or implicit assumptions.
* Cognitive Neuroscience has learned this lesson the hard way. Various
  * radical top-down and bottom-up approaches (Buzsáki, 2020; Krakauer+ 2017;
    Niv, 2021) and
  * many of the promises have been overstated on both sides (Gomez-Marin, 2021).
  * now clear that the simultaneous execution of combined approaches is
    necessary to discover their invariants and reach useful mechanistic
    explanations (Poeppel & Adolfi, 2020). This more pluralistic process
  * takes advantage of the mutual constraints between implementation and other
    levels of explanation (see Fig. 1, right) to arrive at consistent
    mechanistic theories. In addition,
  * to reduce the impact of incorrect assumptions and theories,
    a variety of methodological strategies have been proposed
    to rigorously test the validity of these conjectures. We will discuss
  * how to apply these to the field of Inner Interpretability in the next sec

# 4 how to apply the lessons from cog neurosci to inner interpretabilt

* a conceptual framework for Inner Interpretabil, and concrete method strategies
* Our running example will be factual recall, a frequently studied topic in
  (Hernandez+ 2023; Meng+ 2022; Geva+ 2023; Chughtai+ 2023; Yu+ 2023). We will
  * how the strategies we propose can be applied to study the inner mechanisms
    of language transformers that implement the capacity to recall facts.

## 4.1 Building multilevel mechanistic explanations

* multilevel conceptual framework (Marr & Poggio, 1976, viz.) for better
  analyzing and comparing the performance of machine learning models
  (Hamrick & Mohamed, 2020)
* we show that a multilevel analysis of capacities also provides a useful
  conceptual structure to investigate their inner mechanisms.
  * Each level offers a qualitatively different description of the mechanism
  * ie each level employs a specialized terminology and provides a different
    angle of analysis (see appendix C for a discussion on their separability).
  * A productive research program in Inner Interpretability makes use of
    mutual constraints across the levels
    to arrive at a complete mechanistic explanation.
* Next, we explain how to locate each level of explanats in inner interp projs,
  and how to use mutual constraints between levels
  to converge on useful mechanistic explanations.

### 4.1.1 Computational Problems

### 4.1.2 Algorithmic descriptions

### 4.1.3 Primitive representations and operations

### 4.1.4 Implementation

## 4.2 Building hypotheses and conducting severe tests

Previous work has already emphasized the need for rigorous hypothesis-testing procedures in interpretability research (Leavitt & Morcos, 2020; Räuker et al., 2023). While an increasing number of studies are adopting these practices, there is ample room for improving how hypotheses are derived and empirically tested when evaluating mechanistic proposals. To begin with, candidate hypotheses should be tightly linked to mechanistic conjectures. Continuing with the factual recall example, one possible hypothesis could be: “extraction of subject attributes is conducted in subject tokens via key-value memory pair systems implemented by mid-layer MLP modules”. This only tackles one element of the mechanism but in a realistic experiment, hypotheses should be made about all components of the proposal.

Concrete and falsifiable empirical predictions are derived from mechanistic hypotheses. In the factual recall example, the following empirical predictions could be made: “one or more vectors in the first MLP parameter matrix will encode values that highly activate with subject tokens. The corresponding vectors of the second MLP matrix will produce distributional updates that promote attributes related to the subject.” Empirical predictions should differ from those of a reasonable baseline condition. For instance, they should minimally differ from those made about untrained models. Similarly, it is important to assess whether any other plausible mechanism could produce the same empirical predictions and to compare candidates. Competing mechanistic proposals should have true potential for explaining the capacity (Wilson & Collins, 2019; see e.g., Zhong et al., 2023).

Hypotheses can be evaluated using severe tests (Mayo, 2018), which have been recently introduced to the field of Cognitive Neuroscience to better evaluate how empirical practices and findings contribute to the assessment of models of human cognition (Aktunç, 2014; Bowers et al., 2023). Concretely, empirical observations and the methods used to evaluate them should have a high probability of falsifying a mechanistic proposal if it is incorrect. Severe tests can be extended to the field of AI (Bowers et al., 2023). Inner interpretability researchers should ask themselves: if the hypothesized mechanism is absent, how likely is the method to reveal its absence? Severe tests require work examining the adequacy of the methods themselves, for instance, by exploring whether they can falsify mechanistic hypotheses about a system whose design principles are known.

## 4.3 Designing experiments

Insights about the adequacy of mechanistic proposals can be gained by investigating input conditions that modulate the behavior of the model (Craver, 2006). Certain environmental conditions can precipitate the occurrence of a behavior, inhibit it (Hardcastle & Hardcastle, 2015, e.g., failure modes, see), or modulate it. Experiments can mimic these conditions and evaluate whether hypothesized mechanisms effectively account for the modulation of the model’s capabilities. Failure to provide adequate explanations and predictions suggests missing or erroneous elements in mechanistic proposals. As an example, models may fail to retrieve a fact because it was not available in the training set and thus not learned, or because the prompt was constructed in a way that led to failures in outputting the information (Jiang et al., 2020). Presumably, the mechanisms behind these failures are different, and mechanistic proposals should be able to differentiate them.

In addition to exploring these controlled experimental conditions, mechanisms should also be able to explain behavior under naturalistic conditions. For example, during model deployment, the way users construct prompts to extract factual information is more variable than those of controlled experiments. To be useful for the broader goals of AI, studies should ideally demonstrate that they can explain the manifestation of the capacity in these naturalistic settings.

## 4.4 Testing invariances

Multilevel explanations are often expected to generalize across conditions. Some of these conditions are explicit in the computational description. For instance, mechanisms are expected to remain invariant across input subdomains. In the factual recall case, the capacity could in principle be investigated separately for various fact subdomains (e.g., geography, politics, literature). However, the focus is to be kept on discovering the invariants, since these capacities are hypothesized to be manifestations of a more general capability of the system.

Other invariant conditions are left implicit in the computational explanation. For example, which kind of models are expected to implement the capacity is often left unsaid. Researchers may want to generalize their claims to narrower or broader classes of models (e.g. GPT-3, Large Language Models, Transformers). Typically, mechanisms invariant to initialization and hyperparameter values are sought (Zhong et al., 2023, these often affect the inner workings of models;). Similarly, researchers look for mechanisms that remain valid when the models are scaled up. Whether mechanistic proposals can scale to describe larger models accurately can be supported or challenged by formal analyses (Arora & Barak, 2009, viz.).

## 4.5 Refining mechanistic proposals and conceptual frameworks

Mechanistic proposals are to be continuously improved with new theoretical and empirical findings. When a change to one of the levels of explanation is made, all other levels need to be iteratively revised by imposing mutual constraints. Importantly, mechanistic proposals do not have to be complete to be tested or to be useful more generally. Mechanistic sketches (i.e. explanations that contain gaps), can point to productive avenues for research (Bechtel, 2007; Craver, 2006), within and across research projects, as long as their role in more comprehensive explanations is on the horizon. Indeed, mechanistic proposals of factual recall in the Inner Interpretability literature have been increasingly refined and filled in, evidencing a productive line of work.

Moreover, it is essential to continuously revisit the utility of the adapted conceptual framework and methodological strategies for guiding the development of mechanistic explanations. Newer reappraisals of the multilevel framework, and how it is adapted to Inner Interpretability research, may lead to the formulation of better mechanistic explanations. For example, it has recently been suggested that separate levels should be added to the multilevel framework to describe how intelligent systems learn, and how such learning is the product of evolution (Poggio, 2012). However, adapting these levels to inner interpretability research entails challenges, since the learning constraints/goals and the conceptualization of evolution processes in biological systems cannot be easily extrapolated to that of artificial systems. Future work is needed to conceptualize this adaptation.




# 5 how to better integrate past and future studies and address critiques
