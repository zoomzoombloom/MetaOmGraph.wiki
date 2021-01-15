Differential Expression Analysis
================================

The goal of differential expression analysis (DEA) is to identify
features having different values across two groups of samples. MOG has
five different tests to determine the statistical significance of
fold-change values, each based on different assumptions. These tests
help the user to identify which features are differentially-expressed.
Selecting the most appropriate method and interpreting the results is up
to the user.

Perform a DEA:

![DEAMenu](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEAMenu.png)
1.  From the parent window menubar, CLICK \"Tools --> Differential
    Expression Analysis --> Perform DEA\". This will open the [” Differential Expression Analysis” window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-analysis-window).

2.  In the [” Differential Expression Analysis” window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-analysis-window) select two sample groups and a feature list. CLICK OK to
    start the analysis.

3.  The results will be displayed in a [” Differential Expression Analysis” window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-analysis-window) .

Differential Expression Analysis window
---------------------------------------

The [” Differential Expression Analysis” window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-analysis-window) provides the interface to select the groups and features for
differential expression analysis, and to choose and run the DEA.

![Differential Expression Analysis Window.
](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEAWindow.png)

*Figure 19: Differential Expression Analysis Window.*

The [”Differential Expression Analysis” window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-analysis-window). has the components (left to right, top to bottom):

1.  ![Checkbox](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA1.png) Checkbox: Saves the DEA results to the MOG project. **Note** the MOG
    project also must be saved in-order to retrieve the saved DEA
    results.

2.  ![Select feature list](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA2.png) Select feature list: Choose the features on which DEA analysis will be performed.

3.  ![Method](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA3.png) Method: Choose the statistical test to be applied.

4.  ![n=](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA4.png) n= : Displays total number of samples currently included in first
    group (left table).

5.  ![Group name](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA5.png) Group name: User inputs a name for the first group in this text
    field (left table).

6.  ![Button >](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA6.png) Button: Moves user-selected samples (rows) from the first group to the second group. (left table)

7.  ![Button <](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA7.png) Button: Moves user-selected samples (rows) from the second group to the first group.(right table).

8.  ![Group name](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA8.png) Group name: User inputs a name for the second group in this text field. (right table).

9.  ![n=](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA9.png) n=: Displays the total number of samples currently included in
    the second group (right table).

10. ![Chip](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA10.png) The table on the left of the window (enlarged) shows the samples
    (n=123) in the user-designated \"Seed\" group from a set of microarray studies. Buttons at the bottom add or remove samples.
    \"Add\" button opens up the where a user can search for samples by metadata and add these samples to the group. \"Remove\" button removes the selected rows from the table. \"Search\" opens up where a user can search the samples already included in the list by metadata. The search results are moved to the top and selected.

11. ![OK](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DEA11.png) Press this button to start the differential expression analysis.

Differential Expression Results window 
--------------------------------------

![Differential Expression Analysis Window](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DERWindow.png)

The [Differential Expression Results Window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-results-window) displays the results as an interactive, sortable table. The columns
are:

-   **Name**: displays IDs of each feature.

-   **Mean(log(*Group1*))** contains the geometric means of the
    corresponding features in the first group.

-   **Mean(log(*Group1*))** contains the geometric mean of the
    corresponding features in the second group.

-   **logFC** contains the fold-change of Group 1 vs Group 2 for each
    feature.

-   **Test p-val** contains the p-values from the test used.

-   **Adj. p-val** contains the corrected p-values.

The menubar in the [ "Differential Expression Results" Window](https://github.com/zoomzoombloom/MetaOmGraph/wiki/Differential-Expression-Analysis/_edit#differential-expression-results-window) contains options to save, filter and visualize the
results:

**File** menu: saves results as a text file.

Edit:

    -   **Export Selected to List**: Creates a new list (see Section
        5.3) in MOG's list panel with features (rows) selected from the Result Table.

    -   P-Value filter: Filters results based on a p-value

    -   **P-Value correction**: Selects the p-value correction method (e.g., Benjamini-Hochberg or Bonferroni)

![Fold change results](https://github.com/zoomzoombloom/MetaOmGraph/blob/master/figs/DERWindow.png)

*Figure 20: Differential Expression Analysis Window*

**Plot** : Options to visualize the results. (The options for visualizing
    specific selected features are discussed in Section 7. To visualize the full results:

    -   **FC histogram**: Plots a histogram of the log fold change
        values.

    -   **Volcano Plot** Plots a volcano plot.