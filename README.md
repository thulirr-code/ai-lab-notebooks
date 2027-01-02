# AI Lab Notebooks

Learn AI by solving real problems. Each project is a Python notebook you can run free in Google Colab, with nothing to install.

**You need:** basic Python and a Google account.

## Projects

### 1. Spam filter (classification)

Build a model that decides whether an email is spam, using 3,250 real emails.

| Notebook | Best for | Open |
|---|---|---|
| **Guided** | Beginners. Five short blanks to fill in, with hints and answer checks. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thulirr-code/ai-lab-notebooks/blob/main/spam-classifier/Spam_Classifier_Guided.ipynb) |
| **Solution** | The full project: tuning, confidence scores, a feedback loop and an API. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thulirr-code/ai-lab-notebooks/blob/main/spam-classifier/Spam_Classifier_Solution.ipynb) |

**You will learn:** why accuracy can mislead, how text becomes numbers, how to compare algorithms, and how to choose a threshold.

### 2. Clothing items (multiclass classification)

Build a model that tells a shirt from a sneaker or a bag: 10 classes, using the Fashion-MNIST images.

| Notebook | Best for | Open |
|---|---|---|
| **Guided** | Beginners who finished the spam project. Six short exercises, with hints and answer checks. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thulirr-code/ai-lab-notebooks/blob/main/clothing-items/Clothing_Items_Guided.ipynb) |
| **Solution** | The full project: 7 models compared, tuning, calibration, the top-two gap rule, a shift test and an API. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thulirr-code/ai-lab-notebooks/blob/main/clothing-items/Clothing_Items_Solution.ipynb) |

**You will learn:** how images become numbers, softmax, one-vs-rest and one-vs-one, how to read a 10 × 10 confusion matrix, and when to ask a person instead of guessing.

## How to use a notebook

1. Click **Open In Colab**.
2. Choose *File → Save a copy in Drive* to keep your work.
3. Run the cells in order with **Shift + Enter**.

## About the data

The notebooks download the [SpamAssassin public corpus](https://spamassassin.apache.org/old/publiccorpus/) when they run. It holds real emails from 2002–2003, and some of the spam is explicit. The emails are not stored in this repository. Modern spam looks different, so don't use these models on a real inbox.

The clothing notebooks download [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) by Zalando Research (Han Xiao, Kashif Rasul and Roland Vollgraf, 2017) when they run, with OpenML as a fallback. It is released under the MIT License, Copyright (c) 2017 Zalando SE. The images are not stored in this repository. The models learn from small, centred catalogue images, so they often fail on real phone photos.
