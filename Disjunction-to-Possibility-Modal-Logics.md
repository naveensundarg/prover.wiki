There are two provers implemented for two **disjunction to possibility** modal logics.
These logics  are described by the following two rules given below. Both the provers extend an
abstract prover: [`com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP.java`](https://github.com/naveensundarg/prover/blob/master/src/main/java/com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP.java)

## <img src='https://s3.amazonaws.com/www.naveensundarg.com/images/proverWiki/Lp.png' width="50px"> 
(with **_I'_**)



![LP 1 inference rule](https://s3.amazonaws.com/www.naveensundarg.com/images/proverWiki/LP1.png)

### Implementation

[`com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP1.java`](https://github.com/naveensundarg/prover/blob/master/src/main/java/com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP1.java)

### Tests

_Completeness_: [`src/main/resources/com/naveensundarg/shadow/prover/LP1-completness-tests.clj`](https://github.com/naveensundarg/prover/blob/master/src/main/resources/com/naveensundarg/shadow/prover/LP1-completness-tests.clj)

_Soundness_:[`src/main/resources/com/naveensundarg/shadow/prover/LP1-completness-tests.clj`](https://github.com/naveensundarg/prover/blob/master/src/main/resources/com/naveensundarg/shadow/prover/LP1-soundness-tests.clj)


## <img src='https://s3.amazonaws.com/www.naveensundarg.com/images/proverWiki/Lp.png' width="50px"> 
(with **_I''_**)

![LP 2 inference rule](https://s3.amazonaws.com/www.naveensundarg.com/images/proverWiki/LP2.png)

### Implementation

[`com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP2.java`](https://github.com/naveensundarg/prover/blob/master/src/main/java/com/naveensundarg/shadow/prover/core/propositionalmodalprovers/LP2.java)

### Tests

_Completeness_: [`src/main/resources/com/naveensundarg/shadow/prover/LP2-completness-tests.clj`](https://github.com/naveensundarg/prover/blob/master/src/main/resources/com/naveensundarg/shadow/prover/LP2-completness-tests.clj)

_Soundness_:[`src/main/resources/com/naveensundarg/shadow/prover/LP2-completness-tests.clj`](https://github.com/naveensundarg/prover/blob/master/src/main/resources/com/naveensundarg/shadow/prover/LP2-soundness-tests.clj)