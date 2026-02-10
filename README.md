# Salience-DETR Baseline (with DAVE Dataset)

We use the official Salience-DETR implementation and run it on the DAVE
dataset in COCO format.

Official repo:\
https://github.com/xiuqhou/Salience-DETR

DAVE dataset (COCO format):\
https://huggingface.co/datasets/XijunWang/DAVE

## 1. Prepare the DAVE dataset
You should have DAVE directory structured as:

    dave
    ├── annotations
    │      ├──dave_detection_annotations_train.json
    │      ├──dave_detection_annotations_val.json
    │      ├──dave_vru_detection_annotations_train.json
    │      ├──dave_vru_detection_annotations_val.json
    ├── frames

make sure:

-   filenames match the JSON exactly (.jpg/.JPG)



## 2. Using DAVE Instead of COCO

Salience-DETR uses COCO-style annotations.\
DAVE already follows COCO format, so **no conversion is needed**.

You only need to point Salience-DETR to the DAVE annotation and image folders.


## 3. File to Modify

configs/train_config.py

    coco_path = "dave"  # /PATH/TO/DAVE

## 4. Install & Basic Running

Follow the official Salience-DETR instructions for:

-   environment setup
-   dependency installation
-   training commands

Example (from the repo):

``` bash
CUDA_VISIBLE_DEVICES=0 accelerate launch main.py    # train with 1 GPU
CUDA_VISIBLE_DEVICES=0,1 accelerate launch main.py  # train with 2 GPUs
```

For evaluation:

``` bash
CUDA_VISIBLE_DEVICES=<gpu_ids> accelerate launch test.py --coco-path /path/to/coco --model-config /path/to/model.py --checkpoint /path/to/checkpoint.pth
```

Refer to the repo for full command details.




