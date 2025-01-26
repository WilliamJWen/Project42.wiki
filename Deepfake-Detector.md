# Inspiration 
https://www.cnn.com/2025/01/18/entertainment/video/fake-brad-pitt-ai-image-lcl-digvid
Fake AI image of Brad Pitt used to scam woman out of thousands of dollars

The models can be used as a discriminator to help train other models to generate more realistic pictures through GAN (Generative Adversarial Network);
![GAN](https://github.com/user-attachments/assets/61732410-d635-43cd-9d07-a954cc2125bb)


# Data
- https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images low resolution
- https://www.kaggle.com/datasets/cashbowman/ai-generated-images-vs-real-images
- https://www.kaggle.com/datasets/shahzaibshazoo/detect-ai-generated-faces-high-quality-dataset only for faces
- https://www.kaggle.com/datasets/jacobheldt/syntheticeue-ai-generated-images-dataset contain images from different sources
- https://www.kaggle.com/datasets/awsaf49/artifact-dataset This one has a lot of files, but the folder naming is kinda bad


# Architecture
* CNN:
Excels at identifying spatial features in images, especially at the pixel level, and unnatural lighting.
* ResNet:
Residual Connections: ResNet implement residual connections which is a key feature in avoiding the vanishing gradients problem. Residual connections allow output of any layer of a neural net to be an input of a layer to a non-neighbor layer (jumping over layers).
Vanishing Gradients problem occurs in the training stage of the neural net when calculating the gradients while back-propagating through multiple layers. Derivative typically decreases by a lot when there are many layers. This causes slow or stalled learning which is a big difficulty in training neural nets.
PyTorch provides a ton of pre-trained ResNet models.


# Paper
[Zero-Shot Detection of AI-Generated Images (Sept, 2024)](https://grip-unina.github.io/ZED/) 
* Detecting AI-generated images has become an extraordinarily difficult challenge as new generative architectures emerge on a daily basis with more and more capabilities and unprecedented realism. New versions of many commercial tools, such as DALLE, Midjourney, and Stable Diffusion, have been released recently, and it is impractical to continually update and retrain supervised forensic detectors to handle such a large variety of models. 
* To address this challenge, we propose a zero-shot entropy-based detector (ZED) that neither needs AI-generated training data nor relies on knowledge of generative architectures to artificially synthesize their artifacts. Inspired by recent works on machine-generated text detection, our idea is to measure how surprising the image under analysis is compared to a model of real images. To this end, we rely on a lossless image encoder that estimates the probability distribution of each pixel given its context. To ensure computational efficiency, the encoder has a multi-resolution architecture and contexts comprise mostly pixels of the lower-resolution version of the [this http URL](http://image.since/) only real images are needed to learn the model, the detector is independent of generator architectures and synthetic training data. 
* Using a single discriminative feature, the proposed detector achieves state-of-the-art performance. On a wide variety of generative models it achieves an average improvement of more than 3% over the SoTA in terms of accuracy. Code is available at [this https URL](https://grip-unina.github.io/ZED/).

[AIDE](https://github.com/shilinyan99/AIDE)
* Chameleon Dataset: hard to distinguish for human perception
* AI generated pictures detection is far from being solved

