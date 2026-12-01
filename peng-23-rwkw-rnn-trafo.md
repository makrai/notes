RWKV: Reinventing RNNs for the Transformer Era 
Bo Peng, E Alcaide, Q Anthony, A Albalak, S Arcadinho, S Biderman, H Cao, et al
Findings EMNLP 2023 SIGDAT

Abstract

* Transformers have revolutionized almost all NLP tasks but suffer from memory
  and computational complexity that scales quadratically with sequence length.
* RNNs exhibit linear scaling in memory and computational requirements but
  * hE limitations in parallelization and scalability
* We propose a novel model architecture, Receptance Weighted Key Value (RWKV),
  * combines the efficient 
    parallelizable training of transformers with the efficient 
    inference of RNNs.
* a linear attention mechanism and allows us to 
  formulate the model as either a Transformer or an RNN, thus 
  parallelizing computations during training and maintains 
  constant computational and memory complexity during inference. 
* We scale our models as large as 14 billion parameters, 
  by far the largest dense RNN ever trained, and find RWKV 
  performs on par with similarly sized Transformers, suggesting future work can
* a significant step towards reconciling trade-offs between 
  computational efficiency and model performance in sequence processing tasks.
