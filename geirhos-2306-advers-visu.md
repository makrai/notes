Don't trust your eyes: on the (un)reliability of feature visualizations
Robert Geirhos, Roland S. Zimmermann, Blair Bilodeau, Wieland Brendel, Been Kim
ICML 2024 camera ready version arXiv:2306.04719 [cs.CV]

* How do neural networks extract patterns from pixels? 
  * Feature visualizations attempt to answer this important question by
  * highly activating patterns through optimization. Today, visualization
    methods form the foundation of our knowledge about the internal workings of
  * as a type of mechanistic interpretability. Here we ask: How reliable are
* we developing network circuits that trick feature visualizations 
  into showing arbitrary patterns that are 
  patterns completely disconnected from normal network behavior on natural input
* We then provide 
  evidence for a similar phenomenon occurring in standard, unmanipulated NNs
  feature visualizations are processed very differently from standard input,
  casting doubt on their ability to "explain" how neural networks process imgs
* theory proving that 
  the set of functions that can be reliably understood by feature visualization
  is extremely small and does not include general black-box neural networks.
* a promising way forward could be the development of 
  NNs that enforce certain structures in order to ensure more reliable feat visu
