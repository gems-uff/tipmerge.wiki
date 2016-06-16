### TIPMerge Main Window

Let us consider project Calculator, which employs a feature branch in parallel to the master branch to implement advanced operations. Figure below shows the main window of TIPMerge, where the user can select a project. In this case, we select “/Project/Calculator”. When we click on Recommendation menu item, and then the Get Ranking button, it opens an option that allows the user to select the two branches that they wish to merge. 

![mainwindow](http://uploaddeimagens.com.br/images/000/642/027/full/Screen_Shot_2016-06-13_at_10.24.25_PM.png?1466025278)

### Recommendation
To get the recommendation of developers to merge a pair of branches, the user first selects two branches to merge and triggers our recommendation analysis by clicking on the Run button. Here we select the “/remotes/origin/feature” as Branch 1 and “re-motes/origin/master” as Branch 2. Users can also filter file extension. After that, the user can click at the Run button. Once TIPMerge analyzes the project information, it shows for each developer the files that they have edited and the edit frequency in terms of commits. This information is provided for each branch, both branches, and previous history. TIPMerge shows the information about who changed a file and in which branch when we click on the Plot Contributions button (left bottom of the UI). The user can also check the logical dependencies by clicking at the Get Dependencies button.

![rec1](http://uploaddeimagens.com.br/images/000/642/030/full/Screen_Shot_2016-06-13_at_9.26.09_PM.png?1466025386)

![rec2](http://uploaddeimagens.com.br/images/000/642/031/full/Screen_Shot_2016-06-13_at_9.26.22_PM.png?1466025411)

![rec3](http://uploaddeimagens.com.br/images/000/642/033/full/Screen_Shot_2016-06-13_at_9.26.59_PM.png?1466025429)

![rec4](http://uploaddeimagens.com.br/images/000/642/034/full/Screen_Shot_2016-06-13_at_9.27.16_PM.png?1466025553)

![rec5](http://uploaddeimagens.com.br/images/000/642/035/full/Screen_Shot_2016-06-13_at_9.27.28_PM.png?1466025561)

![rec6](http://uploaddeimagens.com.br/images/000/642/036/full/Screen_Shot_2016-06-13_at_9.27.38_PM.png?1466025568)

![chart](http://uploaddeimagens.com.br/images/000/642/052/full/Screen_Shot_2016-06-13_at_9.28.43_PM.png?1466026171)

### Dependencies
In the Dependencies Analysis window, the user can configure the confidence threshold to visualize the logical dependencies among files (here we selected 0.4 and 0.6). By clicking on the Get Key Files button, TIPMerge shows how key files were changed in each branch and in the common history and clicking in the Get Ranking button, the user accesses the developers recommendation ranking.

![dep1](http://uploaddeimagens.com.br/images/000/642/042/full/Screen_Shot_2016-06-15_at_12.04.53_AM.png?1466025730)

![dep2](http://uploaddeimagens.com.br/images/000/642/043/full/Screen_Shot_2016-06-15_at_12.05.16_AM.png?1466025742)

### Key File Analysis
Although five files have been changed in total, only three of them are key files.

![key1](http://uploaddeimagens.com.br/images/000/642/049/full/Screen_Shot_2016-06-13_at_9.33.53_PM.png?1466026054)

![key2](http://uploaddeimagens.com.br/images/000/642/050/full/Screen_Shot_2016-06-13_at_9.34.06_PM.png?1466026067)

![key3](http://uploaddeimagens.com.br/images/000/642/051/full/Screen_Shot_2016-06-13_at_9.34.26_PM.png?1466026076)

### Ranking
Using a medal-based algorithm, TIPMerge generates a ranked list of developers. For each developer (and each file), it lists the number of gold, silver, and bronze medals. It also shows the branch in which the change was made. Further information can be obtained through a tool tip, by hovering over the medal count. 

![rank1](http://uploaddeimagens.com.br/images/000/642/046/full/Screen_Shot_2016-06-13_at_9.35.02_PM.png?1466025835)

![rank2](http://uploaddeimagens.com.br/images/000/642/047/full/Screen_Shot_2016-06-13_at_9.35.48_PM.png?1466025848)

![rank3](http://uploaddeimagens.com.br/images/000/642/048/full/Tooltip.png?1466025937)
