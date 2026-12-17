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
  + concrete methodological strategies 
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
    which results in misleading or contradictory claims (viz.  Räuker+ 2023). It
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
  * A classic notion of mechanistic explanation is an account of the relevant
    entities, activities, and organizational features (spatial and temporal
    relationships) that interact to have a causal effect (Machamer+ 2000)
  * hE studies seem to equate mechanistic explanations solely with 
    localizing model components that have a causal effect on behaviors of
    interest. For example, researchers develop and make use of 
    * eg intervention methods such as ablation or activation patching, to find
      model components, such as neurons, sub-modules, and circuits, that have a
      causal link with the behavior (e.g.
    Meng+ 2022; Vig+ 2020).
    Yet, mechanistic proposals in these studies contain gaps and are thus
    incomplete. For instance, a neuron with a causal effect on the behavior may
    be localized, but its operation is left unspecified. Or a causally relevant
    circuit may be mapped, but it is not decomposed into a sequence of entities
    performing activities (for good examples of such decomposition see Merullo
   + 2023a; Wang+ 2022).

Proposing incomplete mechanisms as explanations can lead
to a false sense of understanding (Craver, 2006), and can
easily result in mischaracterizing elements in the mecha-
nism. For example, a recent study probing the mechanisms
of factual recall has shown that localizing an entity that car-
ries factual information in a GPT model (e.g., MLP middle
layers) does not mean that intervening in the operations
of this entity will lead to the intuitive outcome: effective
editing of this factual information (Hase+ 2024). This
could be the result of a post-hoc misspecification of the
operation performed by the MLP layers, in the context of
an incomplete mechanistic proposal that did not spell out
step-by-step how the output was produced.

### Attempts at complete mechanisms in Cognitive Neuro-
science. Similarly to the field of Inner Interpretability, a
significant number of studies in Cognitive Neuroscience op-
erate under a lenient definition of mechanistic explanation
(Ross & Bassett, 2024). The term is often used to refer
to findings showing a causal relationship between a neural
component and a cognitive phenomenon, without provid-
ing a process description of how the outcome is produced.
However, researchers have long argued that this type of
work is insufficient to build mechanistic explanations (viz.
Krakauer+ 2017). For instance, previous studies have
shown the difficulty of inferring cognitive function from
neural recordings (Poldrack, 2006), and the insufficiency
of uncovering necessary and sufficient neural circuits for
building mechanistic explanations (Gomez-Marin, 2017).

## 3.2. Issues with levels of abstraction

## 3.3. Issues with bottom-up versus top-down approaches

# 4 how to apply the lessons from Cognitive Neuroscience to inner interpretabilt

* a conceptual framework for Inner Interpretabil, and concrete method strategies

# 5 how to better integrate past and future studies and address critiques
