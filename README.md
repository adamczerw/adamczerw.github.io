# Projects

I've collected and briefly described my (mainly) Data Science projects. I hope you find them interesting!

## *Master's thesis: A computer use agent for business software*

For my master's thesis at Warsaw University of Technology, I built a computer use agent: an AI agent that operates software the way a person does. It looks at the screen, decides what to do next, and uses the mouse and keyboard, so it doesn't need an API.

<video autoplay loop muted playsinline controls width="100%" poster="/assets/images/erp-agent-poster.jpg" aria-label="The agent reads three PDF spec sheets, works out the quantities and issues an invoice in Dolibarr">
  <source src="/assets/images/erp-agent.mp4" type="video/mp4">
</video>

*A real run, about 6x faster. The agent reads three PDF spec sheets, corrects the ordered quantities and issues the invoice. The text at the bottom is the model's own output. The zooms and click markers were added in post-production.*

I tested it on Dolibarr, an open-source ERP system, but very little in the agent is specific to ERP. The same approach should carry over to other applications.

The agent works really well. I built a set of business tasks to test it, on top of the open-source OpenAdapt framework, and it solves almost all of them, run after run, including ones that take more than 50 steps. After each task, SQL checks verify what really changed in the database. A task costs about $0.22 on average.

The agent is written in Python. At each step, a multimodal LLM (Gemini on Vertex AI) gets a long prompt with instructions, the task description, a screenshot and the history of earlier steps. It returns its reasoning and one action as JSON. This is not Google's built-in Computer Use tool: I use Gemini as a regular model, and I built the planning, the set of actions, the step history and the desktop control myself. The application runs on a virtual desktop in Docker, which the agent controls through a VNC client I wrote for it.

At first I expected to need a separate model to locate buttons and fields, so I deployed OmniParser (a tool for grounding) on a GPU machine in AWS. I had to write to AWS support before they let me start one. In the end it wasn't needed: Gemini turned out to be accurate enough to give the click coordinates itself.

The code will be available soon.

## *Satellite Tracking*

In a group of four students, we developed a website that tells you which satellites are visible in the sky at a chosen location. It also provides a cloud cover forecast, which is updated every 15 minutes using our own machine learning models.

![satellites_ui](/assets/images/satellites_ui.PNG)

The goal of this project was to learn about Big Data solutions. We used technologies such as **Apache NiFi**, **Apache Kafka**, and a **Python** library called **River** for online machine learning. For data storage, we used **Azure Data Lake Storage**, **Cosmos DB**, and **MySQL**. Everything was set up in the **Azure Cloud**.

![satellites_architecture](/assets/images/satellites_architecture.png)

My main job was to develop a machine learning model for cloud cover forecasting that would be constantly updated with new weather data. I used the SNARIMAX model for time series forecasting. But besides that, I worked on setting up the cloud and databases, helped with the backend of the website and was kind of a project manager in our team.

Unfortunately, the website is no longer available because we didn't want to pay for the cloud.

## *Boggle Solver*

Boggle is a simple game where you find as many words as possible on a 4×4 letter grid. I've played it with my family for the past 15 years, so I can safely call it our tradition. That’s why I decided to create a **C++** program that finds all possible words on the board. To make it accessible for my parents, I built a website (**Python**+**Flask**) where they can use it.

![Boggle](/assets/images/board_solver.png)

You can find the C++ code [here](https://github.com/adamczerw/BoggleSolver).

## *500 features classification task*

During an Advanced Machine Learning course, we were given a unique dataset consisting of 5000 clients in both the training and test sets, each described by 500 features. Our goal was to predict 1000 clients most likely to accept a specific offer, earning 10 virtual euros per successful sale. However, the challenge was that each feature used incurred a cost of 100 euros. By combining an extensive feature selection process with an ensemble of well-tuned models, we achieved a top-5 result in the class and earned the highest grade. You can read more [here](<https://github.com/adam-narozniak/2024L-DSAdvancedML/blob/main/projects/project2/group3/Narozniak_Czerwonski_Rucinski/AML%20Project%202%20Report.pdf>). Data Science libraries used: **XGBoost**, **LightGBM**, **Scikit-learn**, **Hyperopt**, **Pandas**, **NumPy**, **Matplotlib**.

## *Self-driving car*

While self-studying reinforcement learning I implemented in **Python** one of the algorithms called Off-policy Monte Carlo control. To visualise its capabilities I created a simple desktop app where you can build your own track and make a "car" learn how to navigate it. The source code is in [my Github repo](https://github.com/adamczerw/DrivingCarRL/tree/master).

![car](/assets/images/car.gif)

## *Implementing YOLO*

In [Redmon et al. 2015](https://arxiv.org/abs/1506.02640), the authors introduced a novel object detection model called YOLO. It is still widely used today, although in different and improved forms. To gain an in-depth understanding of how it works, I decided to code it from scratch in **PyTorch**. You can find my **Python** notebook where I walk you through my implementation on [Kaggle](https://www.kaggle.com/code/jomenik/yolov1-pytorch-implementation/notebook) or on [Github](https://github.com/adamczerw/ImplementingPapers/tree/main/YOLO).

![yolo](/assets/images/YOLOcomparison.png)

## *Implementing Variational Deep Embedding (VaDE)*

VaDE is a fascinating unsupervised model for clustering and data generation, proposed by [Jiang et al. 2016](https://arxiv.org/abs/1611.05148). I have implemented it using **TensorFlow** and trained it on the MNIST dataset (images of handwritten digits). Below are some examples of digits generated by my model.

![VaDE](/assets/images/vade_digits.png)

During this project I've learned a lot about building custom models and training loops in **TensorFlow**. But my key takeaway is that even though the paper may initially seem complex and highly theoretical, breaking it down and implementing it step by step makes it much more approachable and helps in developing a deeper understanding of its concepts and practical applications.
You can see the code, brief report, and presentation on [my github repository](https://github.com/adamczerw/ImplementingPapers/tree/main/VaDE).

## *Audio and Image Recognition*

For the Image Recognition project, we built an image classification model to identify 10 different classes from the CINIC-10 dataset. We experimented with two CNN-based models—ResNet and VGG—combining them with various augmentations and transfer learning.

For the Audio Recognition project, we had to develop classification models for the [TensorFlow Speech Recognition Challenge](https://www.kaggle.com/competitions/tensorflow-speech-recognition-challenge) on Kaggle, but without using CNN architectures, which dominated the top-scoring solutions. I learned a lot about working with audio, especially the surprising insight that transforming it into a spectrogram allows it to be treated like an image. Initially, we trained an RNN model, but in the end, we achieved significantly better results using a pre-trained Audio Spectrogram Transformer from **Hugging Face**—outperforming even the winning solutions from the Kaggle competition.

Both projects were implemented using **TensorFlow**. You can check out our reports [here](https://github.com/adamczerw/DeepLearningCourseProjects/tree/main)
