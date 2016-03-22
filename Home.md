# TIPMerge Interface
TIPMerge is a novel tool that recommends developers who are best suited to perform merges, by taking into consideration developers’ past experience in the project, their changes in the branches, and dependencies among modified files in the branches. TIPMerge is implemented in Java and is able to analyze projects versioned on Git, independently of their programming language.

![](http://uploaddeimagens.com.br/images/000/588/784/full/tip-initial_v2.png?1458664326)

## Recommendation
To get the recommendation of developers to merge a pair of branches, the user first selects two branches to merge and triggers our recommendation analysis by clicking on the Run button. Users can also filter file extensions that they know will be irrelevant to the recommendation. Once TIPMerge analyzes the project information, it shows for each developer the files that they have edited and the edit frequency in terms of commits. This information is provided for each branch, both branches, and previous history. The user can also check the logical dependencies by clicking at the See Logical Dependency button:

![](http://uploaddeimagens.com.br/images/000/588/791/full/tip-files.png?1458664565)

## Dependencies
In the Dependencies Analysis window, the user can configure the confidence threshold to visualize the logical dependencies among files. By clicking in the Generate Ranking button, the user accesses the developers recommendation ranking:

![](http://uploaddeimagens.com.br/images/000/588/800/full/tip-dependencies.png?1458665241)

## Ranking
Using a medal-based algorithm, TIPMerge generates a ranked list of developers. For each developer (and each file), it lists the number of gold, silver, and bronze medals. It also shows the branch in which the change was made:

![](http://uploaddeimagens.com.br/images/000/588/815/full/tip-rank.png?1458666367)

## General Analysis

![](http://uploaddeimagens.com.br/images/000/588/894/full/general2.png?1458670457)

![](http://uploaddeimagens.com.br/images/000/588/889/full/general.png?1458670415)

![](http://uploaddeimagens.com.br/images/000/588/892/full/general1.png?1458670443)
