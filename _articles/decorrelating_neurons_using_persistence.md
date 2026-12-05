---
title: "Decorrelating neurons using persistence"
authors: Rubén Ballester, Carles Casacuberta, Sergio Escalera
type: published
date: 2023-12-16
link: "https://openreview.net/forum?id=NJS6568y79"
code: "https://github.com/rballeba/DecorrelatingNeuronsUsingPersistence"
bibtex: "@inproceedings{

ballester2023decorrelating,

title={Decorrelating neurons using persistence},

author={Rubén Ballester and Carles Casacuberta and Sergio Escalera},

booktitle={NeurIPS 2023 Workshop on Symmetry and Geometry in Neural Representations},

year={2023},

url={https://openreview.net/forum?id=NJS6568y79}}"
abstract: "We propose a novel way to regularise deep learning models by reducing high correlations between neurons. For this, we present two regularisation terms computed from the weights of a minimum spanning tree of the clique whose vertices are the neurons of a given network (or a sample of those), where weights on edges are correlation dissimilarities. We explore their efficacy by performing a set of proof-of-concept experiments, for which our new regularisation terms outperform some popular ones. We demonstrate that, in these experiments, naive minimisation of all correlations between neurons obtains lower accuracies than our regularisation terms. This suggests that redundancies play a significant role in artificial neural networks, as evidenced by some studies in neuroscience for real networks. We include a proof of differentiability of our regularisers, thus developing the first effective topological persistence-based regularisation terms that consider the whole set of neurons and that can be applied to a feedforward architecture in any deep learning task such as classification, data generation, or regression."

---
