# Sketch 6: Two ks, One Argument

**Points:** 25 (15 for your submission, 10 for completing your peer review)

## Goal

K-means does not tell you how many clusters to utilize. In class, 379 Cuyahoga County tracts were split two defensible ways, k=2 (the highest silhouette score) and k=4 (the notebook's choice), and neither was wrong. This sketch asks you to make that call on a pair of k values you choose, and then to argue for one of them with evidence.

## Task 1

In a Colab notebook (`scikit-learn` is preinstalled in Colab):

1. Load `cuyahoga_tracts_acs.gpkg` from the course data URL
2. Drop any tract missing a value in the seven clustering columns (`median_hh_income`, `pct_poverty`, `pct_bachelors_plus`, `pct_renter_occupied`, `median_gross_rent`, `median_home_value`, `median_age`). Print how many tracts remain.
3. Standardize the seven columns with `StandardScaler`
4. Pick two different values of k. They do not have to be 2 and 4. Fit `KMeans` for each with `random_state=42, n_init=10` so your results can be reproduced.
5. Map each result as a categorical choropleth (`column=` your cluster label, `categorical=True`, a qualitative colormap such as `tab10`), with the number of tracts in the title.
6. Print the transposed cluster profile table for each k, in original units, as Step 6 of the class notebook did.

## Task 2

Compute the silhouette score for each of your two k values (`sklearn.metrics.silhouette_score`). State both scores. Does the higher score go with the k you argue for below? If not, say why you argued for the other one anyway.

## Deliverables

- Both cluster maps and both profile tables, visible in your notebook.
- Six sentences or fewer: which of your two k values produces the more defensible segmentation, and why? Point to something concrete: cluster sizes, a row of the profile table, how the map reads, or how your pair compares with the k=2 versus k=4 example from class. "It looks better" is not an argument.
- From Task 2: both silhouette scores and the sentence reconciling them with your argument.

## Submission

Submit your Colab notebook link (sharing set to "Anyone with the link can view") or upload the executed `.ipynb` to the Sketch 6 assignment in Canvas.

## Peer review

A classmate will read your submission and respond to it using the fixed peer review form on Canvas. Reviews are attributed (your reviewer's name will be visible to you, and vice versa), so keep your code and comments clear enough for someone else to follow.


