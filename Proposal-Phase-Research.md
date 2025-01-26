# Existing Product
- [SightEngine](https://sightengine.com/detect-ai-generated-images)
  * Well Performance, justified by [research](https://arxiv.org/pdf/2404.14581) (good source for dataset and evaluation method?)

# Data Source
## Kaggle
### Not Very Real
- aroud 3000 Midjouney Generated Pictures with prompt  
https://www.kaggle.com/datasets/cyanex1702/midjourney-imagesprompt
-  low resolution  
https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images low resolution
- https://www.kaggle.com/datasets/cashbowman/ai-generated-images-vs-real-images
- only for faces  
https://www.kaggle.com/datasets/shahzaibshazoo/detect-ai-generated-faces-high-quality-dataset
- contains images from different sources
https://www.kaggle.com/datasets/jacobheldt/syntheticeue-ai-generated-images-dataset
- This one has a lot of files, but the folder naming is kinda bad
https://www.kaggle.com/datasets/awsaf49/artifact-dataset 

### Hyper/Very Real
- Chameleon Dataset from AIDE(GitHub repo): need to email [tattoo.ysl@gmail.com](mailto:tattoo.ysl@gmail.com)
- 10.8k images: relatively low-resolution. 
https://www.kaggle.com/datasets/doctorstrange420/real-and-fake-ai-generated-art-images-dataset
- 3000 Faces  
https://www.kaggle.com/datasets/shavaizbutt/ai-face-dataset-3000-images/data
- AI and Human Art Classification  
https://www.kaggle.com/datasets/kausthubkannan/ai-and-human-art-classification

# Data Processing 
William:  
- Crop all the images to some size: Best not to stretch or compress images
- Ensure both AI and Real pictures have relatively the same resolution and file type


# Architecture
Paul:

* CNN:
Excels at identifying spatial features in images, especially at the pixel level, and unnatural lighting.
* ResNet:
Residual Connections: ResNet implement residual connections which is a key feature in avoiding the vanishing gradients problem. Residual connections allow output of any layer of a neural net to be an input of a layer to a non-neighbor layer (jumping over layers).
Vanishing Gradients problem occurs in the training stage of the neural net when calculating the gradients while back-propagating through multiple layers. Derivative typically decreases by a lot when there are many layers. This causes slow or stalled learning which is a big difficulty in training neural nets.
PyTorch provides a ton of pre-trained ResNet models.

William:
- Transfer Learning
- Pretrainedd CNN model + attention Layer + Fully Connected NN
- Pretrained Model:ResNet, efficientNet, Vgg(outdated), inception...
https://www.analyticsvidhya.com/blog/2020/08/top-4-pre-trained-models-for-image-classification-with-python-code/

# Base Line Model
William:  
- Simple Neural Network Model(few layers): e.g. Tutorial 3: Cats and Dogs 

# Risk Management
William:  
- Quality of Data
- Hardware Constraints: time (pay for Google Colab Pro to mitigate)
   * Use Kaggle
   * Pay for Google Colab Pro to mitigate: 
   * <img width="1143" alt="image" src="https://github.com/user-attachments/assets/07f9c72f-114c-46bd-88be-394591cc8094" />



# Ethical Consideration:
William:
- Data Collection
  * Privacy Concerns: personal or sensitive images being in the dataset
- Limitation
  * If Supervised Learning: The model might fail to detect AI-generated pictures from new and unseen generator
  * Risk of false accusations against legitimate artists
- Impact of Using
  * Discourage creative uses of AI
  * Used as an excuse to surveil the public

# Paper and Github Repo
[Zero-Shot Detection of AI-Generated Images (Sept, 2024)](https://grip-unina.github.io/ZED/) 
* Detecting AI-generated images has become an extraordinarily difficult challenge as new generative architectures emerge on a daily basis with more and more capabilities and unprecedented realism. New versions of many commercial tools, such as DALLE, Midjourney, and Stable Diffusion, have been released recently, and it is impractical to continually update and retrain supervised forensic detectors to handle such a large variety of models. 
* To address this challenge, we propose a zero-shot entropy-based detector (ZED) that neither needs AI-generated training data nor relies on knowledge of generative architectures to artificially synthesize their artifacts. Inspired by recent works on machine-generated text detection, our idea is to measure how surprising the image under analysis is compared to a model of real images. To this end, we rely on a lossless image encoder that estimates the probability distribution of each pixel given its context. To ensure computational efficiency, the encoder has a multi-resolution architecture and contexts comprise mostly pixels of the lower-resolution version of the [this http URL](http://image.since/) only real images are needed to learn the model, the detector is independent of generator architectures and synthetic training data. 
* Using a single discriminative feature, the proposed detector achieves state-of-the-art performance. On a wide variety of generative models it achieves an average improvement of more than 3% over the SoTA in terms of accuracy. Code is available at [this https URL](https://grip-unina.github.io/ZED/).

[AIDE: A Sanity Check for AI-generated Image Detection](https://github.com/shilinyan99/AIDE)
* Paperccepted by ICLR 2025
* Chameleon Dataset(released 2024.12.29): hard to distinguish for human perception
* AI generated picture detection is far from being solved

[MiRAGeNews: Multimodal Realistic AI-Generated News Detection](https://arxiv.org/html/2410.09045v1)
* 11 Oct, 2024
