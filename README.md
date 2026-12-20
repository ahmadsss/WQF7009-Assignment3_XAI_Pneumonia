# WQF7009 Assignment 3: explaining pneumonia predictions on chest X-rays

Pneumonia vs NORMAL classification on the Kaggle dataset
[Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
with three ImageNet-pretrained CNNs (VGG16, MobileNetV2, DenseNet121), compared by F1, and two explanation
methods applied to VGG16: Grad-CAM and LIME (both implemented in the notebook, without an XAI library).

- [Assignment3_XAI_Pneumonia_run2_final.ipynb](https://colab.research.google.com/drive/1Pkhgz4aN88OOb6MqkbOs_gvy8NoJdA3Z?usp=sharing): the executed Colab notebook (Section 0, Tasks 1 to 6, appendix cell).
- `outputs_and_model_weights/`: files the notebook writes to `/content` on Colab: `ckpt/` (trained weights), `manifest.csv`
  (patient-grouped split), `predictions_test.csv`, the figures (`figure*.png`), heatmap arrays (`*.npz`) and the
  result tables (`*.csv`).

The dataset is not included; the notebook downloads it with `kagglehub`. To rerun, open the notebook in Colab with a
GPU runtime and run the cells in order (the appendix cell prints library versions and file checksums).
The `.h5` checkpoints are stored with Git LFS.
