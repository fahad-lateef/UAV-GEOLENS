# UAV-GEOLENS: UAV Geo-localization with Language-ENriched Semantics
We introduce a multimodal UAV geo-localization framework, named UAV-GEOLENS (UAV Geo-localization with Language-ENriched Semantics), which integrates visual and semantic information, going beyond conventional image-only approaches

Conceptual overview of UAV-GEOLENS    

<img src="images/1.png" alt="Description" width="950" height="350">

Offline training and online inference pipelines of UAV-GEOLENS

<img src="images/2.png" alt="Description" width="1000" height="700">

****

## Code: 

The UAV-GEOLENS code will be available soon.

****

## Dataset Tested: 

UAV-GEOLENS was evaluated on three well-known UAV datasets: [UL14](https://github.com/Dmmm1997/DRL), [DenseUAV](https://github.com/Dmmm1997/DenseUAV), and [VPAir](https://github.com/AerVisLoc/vpair).

****

## Experimental Results:

Qualitative UAV-to-satellite retrieval results

<img src="images/3.png" alt="Description" width="800" height="140">

Quantitative results of UAV-GEOLENS on UL14, DenseUAV, and VPAir datasets using Recall@1, 5, 10 metrics.

<img src="images/4.png" alt="Description" width="1200" height="650">

Two qualitative examples illustrating the impact of semantic descriptions on cross-view matching. For each UAV query, the retrieved satellite image from the database shares consistent semantic elements such as buildings, roof structure, vegetation, and road layout. The captions independently highlight these common features, reinforcing the visual correspondence and improving retrieval accuracy.

<img src="images/5.png" alt="Description" width="970" height="250">

****
## Cite this work:
When using or referring to our work, please consider citing our [Paper](https://github.com/fahad-lateef/UAV-GEOLENS):    

Please feel free to start an issue if you have questions about UAV-GEOLENS.

## Acknowledgements

This study was supported by ANR/Institut Carnot ARTS under the TECTONIC project. The authors thank [CIAD](http://www.ciad-lab.fr/)-[UTBM](https://www.utbm.fr/) for their logistical and administrative assistance.

## Inspiration
This work offers a scalable solution to the challenges of UAV-based semantic segmentation, reducing the need for manual annotations and enhancing dataset diversity and applicability. We hope that this will benefit the community and researchers working in the field.

**Attribution Requirement:**
Any work, research paper, or publication that utilizes the UAV-GEOLENS must properly cite and reference it. For academic publications, please refer to our official paper.
