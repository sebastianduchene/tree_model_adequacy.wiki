To add a tree prior you need
* Update BEAUti template by adding it to the `templates/TreePriors.xml` file
* Add a master template for use with the tree prior
* Potentially, add package dependency to the version.xml file

# Update BEAUti template

This is simply a matter of copying from the BEAUti template of the original template in the package containing the prior and pasting in `tree_model_adequacy/templates/TreePriors.xml`.

Then
* remove all operators that affect the tree, since we work with a fixed tree
* update any BEAUti connectors (coded in `<connect>` elements: where it conditions on the tree being estimated (looking for the fragment `Tree.t:$(n)/estimate=true`) remove the condition and/or remove the connector, whatever is appropriate.

# Add master template

The master templates are in the `tree_model_adequacy/master` directory.
These are BEAST XML files where some of the attribute values will be replaced by values from the MCMC.
The format is `<element attr="$(logvalue)"/>`, where `logvalue` is the name of the attribute in the log file produced via the BEAUti template.

# Update package dependency

If the tree prior comes from a package that is not already marked for a dependency in the `tree_model_adequacy/version.xml` file, it should be added with a line similar to the one for Master, which looks like this:

        <depends on='MASTER' atleast='5.1.1'/>

where the `on` attribute refers to the package name and `atleast` refers to the lowest version number with which the tree prior in the BEAUti template works.


