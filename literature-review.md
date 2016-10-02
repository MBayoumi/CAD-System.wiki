**Lung cancer** is the **second** most common cancer among both men and women.
With a mortality of over 90% it is the leading cause for cancer deaths for both sexes.
Early detection of lung cancer on a chest x-ray or computer tomography (CT) image, may increase the patient’s chance of survival.

In this **literature review** we are going to talk about CAD system for lung cancer detection.
there are many papers are published about CAD system for lung cancer detection,Here we will show some method and feature are used in those papers and the result for each method.

1-**Classification of Chest Lesions with Using Fuzzy C-Means Algorithm and Support Vector Machines** by Donia Ben Hassen in LARODEC Laboratory, Higher Institute of Management, University of Tunis

The first class considers the classification process as distinction between true lesions and normal tissues in order improve radiologists accuracy in detecting lung nodules.
The second class adds to the first type of classification another one which distinguishes between the benign lesions and the malign ones.
proposed a system which automatically detects lung lesions from chest radio graphs. The system extracts a set of candidate
regions by applying to the radio graph three different multi-scale schemes.
**Support Vector Machines** (SVMs), using as input different sets of features, has been successfully
applied for the classification of chest lesions to benign and malign.

Selected Features  size, circularity, x-fraction, y-fraction, skewness, kurtosis, homogeneity, correlation

Data set is JSRT.


Result  

![](http://imgh.us/result_4.jpg)



2-**Multi-scale Nodule Detection in Chest Radiographs** by Arnold M.R. Schilham in Image Sciences Institute, University Medical Center Utrecht

The lung field is extracted with an Active Shape Model,The contrast of the image is locally enhanced with a local normalization (LN) filter as a preprocessing step for the blob detector, Lindeberg’s multi-scale blob detector is used to find blobs in the lung fields in the LN images, With a simple classification scheme based on features that result from the
blob detector the number of nodule candidates is reduced, The regions of interest are segmented from the background by multi-scale edge focusing on rays cast radially through the detected blob centers, Finally, using the segmentation, a selected set of features, and a k nearest neighbor (kNN) classifier determine the probability that a candidate represents a nodule

Features,
The first six features are derived directly from the Hessian matrix H and its largest and smallest eigenvector
at the location and scale σ of each detected blob We add the scale σ and two position features (x, y), determined in a local coordinate system with the center of mass of the lung fields as the origin and the standard deviations in the x- and y-directions giving the unit lengths along the axes. Finally, four features are computed from the original image: the mean and standard deviation of the intensity values inside the blob and in a band of width σ around the blob.

Data set is JSRT.


Result,
By accepting 2 nodule candidates per image, we already have an overall probability of 51% to have located the nodule (if there is one in the image) and by accepting 10 candidates per image this chance increases to 69%. If we ignore the very subtle and extremely subtle nodules, these chances are respectively 69% and 85%.

