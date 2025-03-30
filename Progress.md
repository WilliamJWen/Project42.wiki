# 2025
### Week 1: Jan 12 - Jan 18
The team of Nathan, Vedansh, Paul, and William is formed.  
GitHub repository created.  

### Week #: March 23

William: 
- Tried to process data suggested from the paper in the Project Proposal
- Failed because the zip file containing only diffusion data is 21.96 GB. Unable to unzip or upload.
- <img width="500" alt="image" src="https://github.com/user-attachments/assets/d66c7927-b3eb-4383-be16-353061520bfc" />

* Can I split a small portion of the data without unzipping?

### March 29:
 
RandomChop Transformation applies when you return a batch from Data Loader
 `images, _ in dataloader:`

This is good for the training dataset but bad for validation.
Use centerchop for validation dataset, speed things up and more reliable

num_workers = [GPU_CUDA_CORES] / [BATCH_SIZE] (empirical rule)

### March 30:
Modified Nathan's classifier: Add global pooling, activation function and reduce kernel and padding in first layer ...

copy the data from google drive to /content/ will speed things up a lot

