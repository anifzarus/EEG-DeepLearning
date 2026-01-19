Follow these steps to reproduce the experiments and results:

1. Dataset Preparation
- Download the CHB-MIT Scalp EEG Database as specified in the configuration report. / https://physionet.org/content/chbmit/1.0.0/chb01/#files-panel
- The dataset is also included in the provided code ZIP file.

2. Environment Setup
- Install all required Python packages listed in the config Requirements section.
- Download and extract the entire code base.

3. Non-Seizure Data Processing
- No splitting required for non-seizure data.
- Navigate to the Nonseizure-code-and-dataset folder.
- Run:
  - channelCheck.ipynb — verifies the number of EEG channels in EDF files.
  - preprocess.ipynb — preprocesses EEG data for the non-seizure phase.
  - visualize.ipynb — visualizes preprocessed spectrograms.

4. Seizure Data Processing
- First, split the dataset into pre-seizure and post-seizure segments:
  - Navigate to Splittingeventandchannelcheck folder.
  - Run SeizureSplit.ipynb — splits raw EEG data into pre- and post-seizure files based on seizure event annotations.
- For Pre-seizure data:
  - Navigate to Pre-seizureCodeandDataset.
  - Run channelCheck.ipynb and preprocess.ipynb.
- For Post-seizure data:
  - Navigate to Post-seizureCodeandDataset.
  - Run channelCheck.ipynb, preprocess.ipynb, and visualize.ipynb.
- Class balancing: After preprocessing, select an equal number of samples from each class to avoid imbalance.

5. Model Training and Evaluation
- Navigate to the DeepLearningModelCodeandSplit folder.
- Update the data path in the notebook to point to the folder containing preprocessed spectrogram images.
- Run:
  - splitting-test-train-val.ipynb — splits the dataset into train, validation, and test sets randomly to reduce bias.
  - Model training notebooks:
    - CustomCNNmodel.ipynb
    - ResNet50Model.ipynb
    - VGG16model.ipynb
- Evaluate the models and compare performance across seizure phases.

Project Folder Structure:
project/
│
├── Nonseizure-code-and-dataset/
│   ├── channelCheck.ipynb
│   ├── preprocess.ipynb
│   └── visualize.ipynb
│
├── Pre-seizureCodeandDataset/
│   ├── channelCheck.ipynb
│   └── preprocess.ipynb
│
├── Post-seizureCodeandDataset/
│   ├── channelCheck.ipynb
│   ├── preprocess.ipynb
│   └── visualize.ipynb
│
├── Splittingeventandchannelcheck/
│   └── SeizureSplit.ipynb
│
└── DeepLearningModelCodeandSplit/
    ├── splitting-test-train-val.ipynb
    ├── CustomCNNmodel.ipynb
    ├── ResNet50Model.ipynb
    └── VGG16model.ipynb
