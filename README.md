# NNScattering

Nucleon-Nucleon Scattering Calculator, written in C++.

- NN scattering observables which can be computed: phase shift, colomb-matched phase shift, differential cross section, total cross section.

- Chiral nucleon-nucleon interaction up to N3LO can be used, see NN.ini for parameters of N3LO-EMN(500). Other types of interaction can also be easily implemented.

- Phase shifts are calculated by solving LS equation with matrix inversion method in momentum space.

- The evaluation of interaction matrix elements are by aPWD method by J. Golak.

- The code is compiled with xmake, see contents in xmake.lua. Of course a naive Makefile would be possible, too.

- If you have any futher needs or questions, just contact me: rongzhe_hu@pku.edu.cn
