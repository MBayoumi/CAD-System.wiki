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



3-**Optimal image feature set for detecting lung nodules on chest X-ray images**, by Jun Wei, in Graduate School of Bio-Applications and Systems Engineering Tokyo University of Agriculture and Technology 

CAD system consists of four processing steps: 1) location of tumor candidates by using adaptive ring filter, 2) extraction of the boundaries of tumor candidates, 3)extraction of feature parameters, 4) discrimination between the normal and the abnormal regions.
Adaptive ring filter, which is a kind of convergence index filter (CI filter), is employed to extract tumor candidates.
It evaluates the degree of convergence of gradient vectors to the pixel of interest.Its output does not depend on the contrast of the region of interest to its background.
Actually, we have found highly ranked local peaks of the outputs of the adaptive ring filter correspond to the summit of tumors.
In this work, the top 25 peaks on each X-ray image are detected as the tumor candidate location. At each tumor candidate location, the boundary of the candidate is estimated by using a two-step process.
In the first step, Iris filter, which is another kind of CI filter, is used to estimate the fuzzy boundary.
Then, SNAKES algorithm is applied to the output image of the Iris filter to obtain the boundary of the tumor candidate.
It is called a suspicious region (SR), Feature parameters are calculated for each SR. The discrimination between the normal and the abnormal regions is performed using a statistical method based on the Maharanobis distance measure. 
Features,are extracted from each of multi-resolution images. Various kinds of filtering or transformation such as **Fourier transform, Wavelet transform, spatial difference, Iris filtering, adaptive ring filtering**. can be applied to each image. Those transformed images give another various kinds of features. The total number of features extracted from the multi-scale images and their transformed ones can be well over one thousand. Among them we can expect to derive the optimal feature set by which the performance of the CAD system can be vastly improved. This project is the work-in-progress and this paper shows the results of the preliminary study using the original images.


Features
Four kinds of filtered images, that is, the original image reduced by 114, the output images
of the iris filter and the adaptive ring filter, and the difference image obtained by applying
the Sobel filter were used to extract features, and the number of features examined in the
following experiments is 210. These features can be categorized into four types as follows.
(I) Geometric Features
Six geometric features are calculated from the binary SR region. They are Spreadness,
Circularity, Area, Equivalent radius, Distance from the candidate point to the pulmonary hilum, and Flatness.
(2) Contrast Features
Generally, tumor region is brighter than its background on x-ray image. So, the contrast
information can be used as features. In this work, nine kinds of features are
calculated from SR regions on each of 4 kinds of filtered images. The total number of
features related to the contrast is 36.
(3) First-Order Statistics
First-order statistics are calculated from two histograms of the grey-scale values. They are
obtained from two regions. One is called the inner region which covers the core region of
SR. The other one is called the outer region which corresponds to the boundary area of
SR. The histograms are obtained from 4 kinds of filtered images. Features calculated from each histogram include mean, standard deviation, contrast, skewness, kurtosis, energy and
entropy. The total number of first-order statistical features is 56.
(4) Second-Order Statistics
Co-occurrence matrix method has been adopted to extract features of second-order statistics.
They are obtained by using Haralick transformation. Co-occurrence matrix is the two-dimensional histograms of the frequency of the joint occurrences of two pixels with a displacement and an orientation. In this work, they were set to 2 pixels and 90°, respectively. Co-occurrence matrices are obtained from the inner and the outer regions of each SR. The fourteen scalar statistical properties were calculated from a co-occurrence matrix. Four kinds of filtered images were used to calculate it. Therefore, the total number of features related to the second-order statistics is 112.


Data set is JSRT.


Result,
The optimal feature set among 210 features has been identified using the **forward stepwise**
**selection method**. The average number of false positives per image attained by the optimal
feature set is as low as 5.4 per image where the true positive detection rate is 80%. The
spatial resolution of the X-ray images used in this paper is 0.7mm per pixel. It is low
enough to remove fine structures of candidate regions. However the experimental results
shown in this paper is promising. Experiments using images with higher spatial resolution
and much more features are now in progress.



4-**Nodule Detection in Chest Radiographs**, by Burçin Buket Oğul, in Sabanci University, Faculty of Engineering and Natural Sciences, Istanbul, Turkey

Nodule Candidate Detection and Segmentation For nodule candidate detection we first employ an intensity based blob detection algorithm, Lindeberg’s multi-scale blob detection scheme . The idea of this Laplacian of the Gaussian (LoG) based algorithm is to extract blobs by detecting scale-space maxima. Using 154 images, this algorithm missed 10 positives before feature extraction process with an average of 164 false positives per image.
As a result of the high number of false positives, we try to use a different methodology to extract possible nodule
regions. Rather than using intensity based methods, we study Convergence Index (CI) based methods which are proven to be the best nodule candidate detectors throughout different types of detectors.
CI filters use the directions of the gradient vectors in circular regions which have brightness values that decreases from center to edges. In these regions the gradients point towards the center of the object which results with a high CI value. We have studied 5 variations of CI filters: Convergence Index, Adaptive Ring Filter, Sliding Band Filter, IRIS Filter and Weighted Convergence Index (WCI) filters.
WCI is different than regular CI filter in two ways. First, it operates on three different levels instead of one radius and then the weights are different for these levels, the highest being the closest to the center. After candidate detection and binarization of WCI image, we remove very small and large components which cannot be nodule by morphologic opening operator. Small components are described as the regions which have less connected pixels than 20 and large components are the ones which have more connected pixels than 400. Then we found regions that are not circular using two operators, ratioAxis and areaRatio. While the former found the elongated regions, the latter looks the ratio between area and axis lengths.To identify nodule boundaries, an adaptive distance based threshold algorithm is applied to each nodule
candidate as explained in detail by [3]. To eliminate overlapping nodule candidates, the candidate with the highest WCI value is kept while others are removed.


Features,
In literature there is a wide range of feature set to describe each nodule candidate For each nodule candidate, we extract a total of six sets of features:Position features,Texture features useful for classification.
Intensity features: Several values are calculated to describe the gray level distribution of the pixels inside and
outside of the nodule region.
Gaussian features: Since we do not have a prior knowledge about the size of the nodules, we use the **multi-scale**
**Gaussian filter**, Gradient features: Except the value that comes from the Entropy of the Gradients, all of the computed values, Gradient Magnitude, Radial Deviation and Radial Gradient. To our knowledge, Entropy of the Gradients has not been used in the literature before.
Detector features: These features are calculated using Hessian matrix of LCE image

Dataset is JSRT


Results,
CI filter results with 42 False Positives (FP) per image but missed 30 nodules on resampled images. Only 1 nodule
out of all missed is related with threshold, while others are not visible even in CI results. In the second study with enhanced images we missed 8 nodules but number of FPs increased to 98. IRIS filter enhanced many structures but not nodules, resulting with too many fps per image and doesn’t seem promising. ARF on resampled images results with 13 missed nodules and an average of 95 false positive per image. Using enhanced image instead of resampled image does not provide any improvement on results. We missed 14 nodules and get 117 fps per image on our study with ARF on enhanced image. Using global thresholding technique on SBF as we did on other filters, we missed 23 nodules with an average of 88 fps. Local thresholding, Sauvola, in SBF reduces the missed nodules from 23 to 16 but increases fp per image from 88 to 115. We perform our final experiments on WCI filter. Using enhanced images as input to WCI filter, we missed 6 nodules and got 98 fps per image. Since we got optimal sensitivity/missed nodule count rate using WCI filter, we choose to use this filter as nodule candidate detection in our system.



5-**Computer Aided Diagnosis System based on Machine Learning Techniques for Lung Cancer**, by Hamada R. H. AI-Absi, in Faculty of Science and Information Technology University Teknologi PETRONAS,31750 Tronoh, Perak, Malaysia


In this paper, machine learning techniques have been utilized to develop a computer-aided diagnosis system for lung cancer.
The system consists of feature extraction phase, feature selection phase and classification phase.
For feature extraction/selection, different wavelets functions have been applied in order to find the one that produced the highest accuracy.
Clustering K-nearest-neighbor algorithm has been developed/utilized for classification.
Japanese Society of Radiological Technology's standard dataset of lung cancer has been used to test the system. The data set has 154 nodule regions (abnormal) and 92 non-nodule regions (normal).
Accuracy levels of over 96% for classification have been achieved which demonstrate the merits of the proposed approach.


a-Feature extraction is an important step in CAD systems.
The extraction of features that represent medical images of specific organs is an important issue.
Multi-resolution methods such as Wavelet Transform (WT) have been widely used in feature extraction due to its quality compared with other feature extraction methods.


b-Classification
A classifier that is a combination between K-means modified algorithm and K-Near Neighbor (K-NN) is applied in this research.
This classifier was developed by Samir Brahim
Cluster-K-Nearest Neighbor Classifier (C-K-NN)
Cluster-K-Nearest Neighbor is a classifier that combines two algorithms that are K-means modified algorithm and KNearest
neighbor. K-means is used to cluster the data into classes and sub-classes with a centre point to represent each
class and K-Nearest Neighbor is used to classify new data by calculating the Euclidean distance between the centre
point of each class and the new data. With this combination the classification is more accurate in less time.


Dataset is JSRT


Result, 

![](https://scontent-cai1-1.xx.fbcdn.net/v/t34.0-12/14569643_1160708667285079_193062691_n.jpg?oh=bbb6ddb3a45a9cc53aa98f12869e9f0c&oe=57F48D1D)



6-Detection of Lung Nodule Candidates in Chest Radiographs, by Carlos S. Pereira


Most of the proposed computer-aided diagnosis (CAD) systems adopt a two-stage approach, with an initial selection of nodule candidates, followed by the reduction of false positives, frequently based on the extraction of features and classification of the pre-selected areas.

This paper presents an automated method for the selection of a set of lung nodule candidates, which can constitute the first stage of a CAD system for the detection of pulmonary nodules. The two lung field areas are initially enhanced
with an innovative operator, the sliding band filter (SBF), which belongs to the class of convergence index (CI) filters. The result is further processed with a watershed segmentation method that divides each lung field into a set of nonoverlapping areas. Suspicious nodules locations are associated with the regions containing the highest regional maximum values. In order to reduce the influence of the blood vessels near the mediastinum, the filtered image is multiplied by a
mask that assigns to each lung field point an a priori probability of belonging to a nodule. The proposed method, whose result is an ordered set of lung nodule candidate regions, is just the initial phase of a complete computer-aided diagnosis system for the detection of lung nodules in chest radiographs. The structure of the paper is as follows. The next section gives

*** Enhancement ***
methods => IF - ARF - SBF
iris filter (IF)
is an adaptive coin filter whose region of support can change in each direction.
The adaptive ring filter (ARF) uses a ring-shaped region whose radius changes
adaptively.
SBF:
The new enhancement filter proposed in this paper, called sliding band filter
(SBF), is also a member of the CI filter class as its output is also a measure of
the degree of convergence of gradient vectors.

*** Detection of Lung Nodule Candidate Regions ***

two phases:
*aims at delineating and enhancing the lung field regions using the SBF
*a probability value is assigned to each lung field pixel, and afterwards these two areas are subdivided into smaller non-overlapping regions,
 with the goal of identifying probable locations of nodules.
-output of SBF :image result  is strongly influenced by the blood vessels and bronchi that are located near the mediastinum.

-a probability value is assigned to each lung field pixel according to equation
 P(x) = 1 - e^-ax^n(1 - p0).

-watershed segmentation


Dataset JSRT

Result:
an average of two false positives per image, our method achieved a sensitivity of 0.45, while this value is increased to
0.55 when four false positives are accepted. These results can be considered very
promising, because we intend to use this initial set of candidates as input for a
final stage of classification that will further validate or reject each one of these candidates as a probable lung nodule.

