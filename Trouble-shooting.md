# Cannot find tree files
This can happen because the rootdir is not properly specified.

Another reason can be that BEAST could not start on the tree file, for instance because the tree is larger than the default origin value in the master template. The easiest way to do trouble shooting is to run BEAST on one of the beast.xml files that you can find in a sub-directory of the rootdir. BEAST will produce some error messages that may be useful in diagnosing the problem, and you can change the master template file (e.g. by increasing the value of the origin in the master XML).