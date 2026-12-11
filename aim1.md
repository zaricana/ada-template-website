# Aim 1

## Does clinically defined severity emerge from donor profiles? Where do profiles support or contradict the assigned clinical severity, and which cell types are most informative for separating particular severity groups?

Shared methodological decisions are documented in
metadata exploration and
molecular exploration.These methodological decisions are explained in introduction [introduction](introduction.md). 


The first question is: *What are the samples that we are going to include into our analyses?*

Based on the coverage, we initially restrict the molecular representation to cell types with available expression profiles for at least 90% of COVID-19 donors. This would mean having 69 out of 89 donors available, meaning 77.5%. More importantly, this would lead to the even lower retention among Critical donors.  Hence, to retain more donors, we allow a limited number of missing cell-type profiles, which will be imputed after covariate adjustment. By allowing at most three missing cell-type profiles per donor, we retain 86 donors (96.6%), with only 2.7% of donor–cell-type profiles requiring imputation. We proceed with this representation and will assess the sensitivity of our results to this choice using complete profiles.
The final retained cohort comprises the following patients: 
-	9 Asymptomatic
-	23 Mild
-	30 Moderate
-	12 Severe
-	12 Critical



The next question is: *How many genes per cell type and donor are to be taken for profiling?*

For each well-covered cell type, we normalize the raw pseudobulk counts to log-CPM, filter lowly expressed genes and select up to 500 highly variable genes across donors. In this process, clinical severity labels are not used during gene selection. Likewise, the genes were selected according to the cell type, as the genetic active programs are cell and stage specific. Finally, we do not keep cells with a low gene count as the variance would be too large. 
For any data analyses, it is crucial to establish what parameters contribute the most to the variance.  Therefore, in this part of the study, we construct three molecular representations to investigate the influence of age and collection site on molecular structure:

- The first representation is named **Unadjusted** and contains the original expression profiles.
- The second one is **Severity-blind**, in which the age and site effects are subtracted  without accounting for clinical severity.
- **Severity-preserving**  representation considers age, site and clinical severity in the regression model.

Covariate adjustment has to be performed separately for each cell type because, as explained above, some donors are missing between one and three cell-type profiles. Therefore, each cell type was represented by a regression, in which the rank, residual degrees of freedom and condition number were calculated.
All regressions are fully ranked, with sufficient residual degrees of freedom and no indication of numerical instability. We can therefore proceed with covariate adjustment for all 13 cell types.

Next, for each cell type, we fit a linear regression for all selected genes using the available donor profiles. We then subtract the estimated age and site effects, retaining the remaining molecular variation.

![Molecular variance before and after covariante adjustement](images/Variance_explained.png)
*Figure 1: Molecular variance before and after covariate adjustment*

Collection site explains a substantial proportion of molecular variance (29.78%), highlighting the importance of covariate adjustment.

Both adjustment methods (“Severity-blind”, “Severity-preserving”) significantly reduce the variance associated with age and site. As expected, the severity-blind adjustment reduces the variance compared to unadjusted samples.
After subtracting the age and site variances, severity contributes to variance, only. These analyses revealed that severity in unadjusted representation contributes to variance (4.25%) compared to before covariates substruction (7.74%), indicating that age and severity are confounding. We retain all three representations for the following analyses.
