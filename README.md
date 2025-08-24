# MaskRCNN code for training on our dataset

To run this code you need :

1. Create virtual environment and install dependences

```bash
python -m venv venv
source venv/bin/activate  
pip install -r requirements.txt
```

2. Download the dataset, you can find the dataset at this [link](https://drive.google.com/file/d/1dxCTc9jSKJ8e2pDNeLLBcHcxHVaPJzD_/view?usp=drive_link).
3. Run mlflow server

```bash
mlflow ui --backend-store-uri mlruns --port 5000
```

4. Run the training script in jupyter notebook.
   1. Restart the kernel after installing the dependencies.
   2. Run the all cells in order.
