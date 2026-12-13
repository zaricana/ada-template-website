# Aim 1

## Does clinically defined severity emerge from donor profiles? Where do profiles support or contradict the assigned clinical severity, and which cell types are most informative for separating particular severity groups?

Shared methodological decisions are documented in
metadata exploration and
molecular exploration.These methodological decisions are explained in introduction [introduction](introduction.md). 


### The first question is: *What are the samples that we are going to include into our analyses?*

Based on the coverage, we initially restrict the molecular representation to cell types with available expression profiles for at least 90% of COVID-19 donors. This would mean having 69 out of 89 donors available, meaning 77.5%. More importantly, this would lead to the even lower retention among Critical donors.  Hence, to retain more donors, we allow a limited number of missing cell-type profiles, which will be imputed after covariate adjustment. By allowing at most three missing cell-type profiles per donor, we retain 86 donors (96.6%), with only 2.7% of donor–cell-type profiles requiring imputation. We proceed with this representation and will assess the sensitivity of our results to this choice using complete profiles.
The final retained cohort comprises the following patients: 
-	9 Asymptomatic
-	23 Mild
-	30 Moderate
-	12 Severe
-	12 Critical



### The next question is: *How many genes per cell type and donor are to be taken for profiling?*

For each well-covered cell type, we normalize the raw pseudobulk counts to log-CPM, filter lowly expressed genes and select up to 500 highly variable genes across donors. In this process, clinical severity labels are not used during gene selection. Likewise, the genes were selected according to the cell type, as the genetic active programs are cell and stage specific. Finally, we do not keep cells with a low gene count as the variance would be too large. 
For any data analyses, it is crucial to establish what parameters contribute the most to the variance.  Therefore, in this part of the study, we construct three molecular representations to investigate the influence of age and collection site on molecular structure:

- The first representation is named **Unadjusted** and contains the original expression profiles.
- The second one is **Severity-blind**, in which the age and site effects are subtracted  without accounting for clinical severity.
- **Severity-preserving**  representation considers age, site and clinical severity in the regression model.

Covariate adjustment has to be performed separately for each cell type because, as explained above, some donors are missing between one and three cell-type profiles. Therefore, each cell type was represented by a regression, in which the rank, residual degrees of freedom and condition number were calculated.
All regressions are fully ranked, with sufficient residual degrees of freedom and no indication of numerical instability. We can therefore proceed with covariate adjustment for all 13 cell types.

Next, for each cell type, we fit a linear regression for all selected genes using the available donor profiles. We then subtract the estimated age and site effects, retaining the remaining molecular variation.

![Molecular variance before and after covariante adjustement](images/Variance_explained.png)
*Figure 9: Molecular variance before and after covariate adjustment*

Collection site explains a substantial proportion of molecular variance (29.78%), highlighting the importance of covariate adjustment.

Both adjustment methods (“Severity-blind”, “Severity-preserving”) significantly reduce the variance associated with age and site. As expected, the severity-blind adjustment reduces the variance compared to unadjusted samples.
After subtracting the age and site variances, severity contributes to variance, only. These analyses revealed that severity in unadjusted representation contributes to variance (4.25%) compared to before covariates substruction (7.74%), indicating that age and severity are confounding. We retain all three representations for the following analyses.


### Principal component analyses: 
In the next step we plot variance explained to the principal component numbers using three molecular representations. As shown in Figure n, the adjusted representations show less variance explained (8% compared to 24%). This indicates that age and site are major contributors to the first principal components. 

To determine how many principal components to retain, we compare the observed explained variance with a reference distribution obtained by independently shuffling each feature across donors. These comparisons revealed that first ten principal components are influenced mostly by age and site of collection.

![PCA vizualization of the first 2 principal components](images/PCA_visualization.png)
*Figure 10: PCA visualitation*


If we visualize the first two principal components of each representation, colored by clinical severity and collection site, we can clearly see that site contributes the most. 



### kNN 
![Silouhaite and DB score](images/Silouhaite_DBI_score.png)
*Figure 11: silhouette score against Leiden resolution (left), Davies-Bouldin Index against Leiden resolution (right)*
In the scope we plotted on left the silhouette score against Leiden resolution. On this graph we see clearly that the adjusted representations result in overlapping clusters, since the silhouette scores are close to zero.
The other parameter, Davies-Bouldin Index (DBI), confirms that the adjusted representations would lead to overlapping widely spread clusters, since values range between 2.478 and 2.766. From these graphs we can find the resolution that maximizes the silhouette score. 
<div style="display: flex; align-items: center; gap: 20px;">

  <div style="flex: 1;">
    <img src="images/Best_resolution.png" 
         alt="Best resolution of each repesentation" 
         style="width: 100%; height: 100px; object-fit: contain; border-radius: 8px;">
        <figcaption style="font-size: 0.85em; color: #212121; 
                       text-align: center; margin-top: 8px;">
            <strong>Table 2:</strong> Each repesentation resolution that maximizes the silhouette score.
    </figcaption>
  </div>

  <div style="flex: 1;">
    <p>
        Hence, all three representations achieve their highest silhouette score with two clusters. This suggests that much of the original clustering structure is associated with age and site. 
    </p>
  </div>

</div>
 

Let’s see the cluster compositions:
![Silouhaite and DB score](images/Cluster_composition.png)
*Figure 12: Cluster composition by severity (above), by site of collection (below)*

At first glance, it is evident that all severity groups are present in both clusters, meaning no clear separation. Both adjustment methods change to a certain degree the proportion of severity groups but again with no clear separation.
The lower histograms show that before adjustment, the two clusters separate Newcastle donors from Cambridge and London donors, confirming the strong influence of site on the molecular structure. As expected, after adjustment, both clusters have similar site distributions.
