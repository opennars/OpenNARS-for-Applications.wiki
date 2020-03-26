Done:

- NAL 1-8 reasoning supported, and the corresponding Narsese.

TODO for v0.8.3: 

- make HashTable generic as we will need it at different places as well
- replace Narsese_atomNames array with a hashtable so that the parser doesn't need to search for atoms (0.5ms with 64K)
- getting rid of the unique atom amount restriction altogether, meaning there doesn't need to be a finite input "term alphabet" anymore, even though 65K is enough for all the practical purposes we had so far. This will be done efficiently using a form of reference counting according to [InfiniteAtoms.pdf](https://github.com/opennars/OpenNARS-for-Applications/wiki/InfiniteAtoms.pdf)
- more efficient goal handling by making sure these events go through cycling events queue as well.
- potentially more efficient prediction handling
- Remove need for implication terms in concept implication table
- Explore lockfree datastructures further to make multithreading more effective

Future TODO:

- Upload Wiki according to the system architecture publication once it's through review.

- More NAL features will be added incrementally in the following releases.

- The compatibility with OpenNARS's parser will be further improved.