Done:

- NAL 1-8 reasoning supported, and the corresponding Narsese.

TODO for v0.8.3: 

- make HashTable generic as we will need it at different places as well (**done**)
- add Hashtable for Narsese_atomNames array so that the parser doesn't need to search for atoms (0.5ms with 64K) (**done**)
- getting rid of the unique atom amount / finite input "alphabet" restriction altogether, meaning there doesn't need to be a finite input "term alphabet" anymore, even though 65K is enough for all the practical purposes we had so far. This will be done efficiently using a form of reference counting according to [InfiniteAtoms.pdf](https://github.com/opennars/OpenNARS-for-Applications/wiki/InfiniteAtoms.pdf) (**cancelled**, as it's not an issue in practice, and due to efficiency concerns, 32 bit atoms reduce the efficiency considerably, and a constructed 24 bit type which would safe memory even more so)
- efficient inverted concept index support (**currently worked on**)
- more efficient goal handling due to efficient var matching realized via previous point
- potentially more efficient prediction handling
- Explore lockfree datastructures further to make multithreading more effective (**postponed** to v0.8.4)

Future TODO:

- Upload Wiki according to the system architecture publication once it's through review.

- More NAL features will be added incrementally in the following releases.

- The compatibility with OpenNARS's parser will be further improved.