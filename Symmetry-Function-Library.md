C++ library to evaluate symmetry functions.

The main functionality is contained in the eval() method.
It returns a list (length number of atoms) containing a numpy array of the numeric values of all symmetry functions centered on each atom. The list is sorted by atom type. Ordering of the symmetry functions is taken from [Artrith, Hiller, Behler Phys. Status Solidi B **250**, No.6 2013](http://onlinelibrary.wiley.com/doi/10.1002/pssb.201248370/abstract).