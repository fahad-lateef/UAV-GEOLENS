# UAV-GEOLENS: UAV Geo-localization with Language-ENriched Semantics
This repository contains the official implementation of **UAV-GEOLENS**, a multimodal UAV geo-localization framework that integrates visual and semantic information, going beyond conventional image-only approaches.

Conceptual overview of UAV-GEOLENS    

<img src="images/1.png" alt="Description" width="1000" height="700">

Offline training and online inference pipelines of UAV-GEOLENS

<img src="images/2.png" alt="Description" width="1000" height="700">

****

## Code: 
 - Source code and training scripts will be released soon
 - Pretrained checkpoints are currently being prepared
 - Full documentation and tutorials are under development

Stay tuned for updates — we’ll release everything.

****

## Dataset: 
We trained and evaluated our model using the [UL14](https://github.com/Dmmm1997/DRL), [DenseUAV](https://github.com/Dmmm1997/DenseUAV), and [VPAir](https://github.com/AerVisLoc/vpair) datasets.

You can download it from [Here](https://github.com/fahad-lateef/UAV-GEOLENS)
> Please follow the dataset’s license and citation terms before use.

****

## Installation:

```bash
git clone https://github.com/fahad-lateef/UAV-GEOLENS.git
cd UAV-GEOLENS 

(Optional) Create and activate a virtual environment
python -m venv UAV-GEOLENS
source venv/bin/activate  # on Windows: venv\Scripts\activate

Install dependencies
pip install -r requirements.txt

```
****

## Usage:
Once released, you’ll be able to:

**Train a model**
```bash 
python train.py --config configs/your_config.yaml
```

**Evaluate**
```bash
python eval.py --checkpoint path/to/checkpoint.pth --dataset path/to/data 
```

****

## Experimental Results:

Qualitative UAV-to-satellite retrieval results

<img src="images/3.png" alt="Description" width="400" height="140">

Quantitative results of UAV-GEOLENS on UL14, DenseUAV, and VPAir datasets using Recall@1, 5, 10 metrics.

<img src="images/4.png" alt="Description" width="800" height="1200">

Two qualitative examples illustrating the impact of semantic descriptions on cross-view matching. For each UAV query, the retrieved satellite image from the database shares consistent semantic elements such as buildings, roof structure, vegetation, and road layout. The captions independently highlight these common features, reinforcing the visual correspondence and improving retrieval accuracy.

<img src="images/5.png" alt="Description" width="970" height="750">

****
## Cite this work:
When using or referring to our work, please consider citing our [Paper](https://github.com/fahad-lateef/UAV-GEOLENS):    
****
## Contributing:
****
Contributions are welcome!
If you’d like to report a bug, request a feature, or contribute code, please open an issue or pull request..
****
## Contact:
For questions or collaborations, reach out at:

> fahad.lateef@utbm.fr
> mohamed.kas@utbm.fr

****
## Acknowledgements
This study was supported by ANR/Institut Carnot ARTS under the TECTONIC project. 

We would like to thank [CIAD](http://www.ciad-lab.fr/)-[UTBM](https://www.utbm.fr/) for their support and resources:

<p align="center">
  <img src="images/ciad.png" alt="Org 1" width="200"/>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="images/utbm.png" alt="Org 2" width="200"/>
</p>

****
## License
This project is released under the______ License
