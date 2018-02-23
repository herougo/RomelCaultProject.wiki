# Full Descriptions

- word prediction
  - (1h) tokenizer code (convert text to a list of tokens) - wrapper around NLTK's tokenizer
  - (2h) vectorizer and word embedding code (convert a vocab word to an integer - wrapper around gensim and Word2Vec
  - (3h) understand Keras and create a simple Sequential model with: LSTM (hidden size 200), LSTM (hidden size 200), Dense (hidden size 100) wrapped in a TimeDistributed layer.
  - (1h) dataset generator - with the text, the generator should be an iterator of (x, y) tuples where x and y are numpy arrays

- image classification

  - Look at "Fine-tuning the top layers of a a pre-trained network" in https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
  - copy the code and change the code to use softmax and categorical crossentropy
  - use a wrapper class for the code (ie VGGFinetune with .fit, .predict methods)
  - prepare an image dataset using ImageDataGenerator

- GAN API
  - look at: https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/gan
  - prepare an image dataset using ImageDataGenerator

# Possible Projects

Easy

- Image Classification by finetuning a pretrained network
- (Albert) Kaggle dataset (eg. Pokemon, movie dialogue, song lyrics, hearthstone cards)
- (Albert) Using the tensorflow GAN API to generate images
- Connect Four AI with  Alpha-Beta pruning
- Tetris with genetic algorithms

Medium

- Predicting the next word (can be used to generate sentences)
- (Albert) Image Segmentation (ie labeling pixels) using U-Net
- (Albert) Sentdex Chatbot tutorial
- Deep Q Learning for Atari games
- (Albert) Machine Translation

Advanced
- Image Captioning MS Coco
- (Albert) Deep Learning Chatbot from Scratch
- (Albert) Question Answering
- Connect Four with AlphaGo approaches

# Other Possible Tasks

image tracing
image completion
image resizing
image denoising
segmementation
pose estimation
facial recognition

parse trees
POS tagging
relationship extraction
coreference resolution
dependency parsing

# "AGI" Attempt

This project is about creating a cognitive agent which can build off the advantages of computers (ie heuristics, exact memory, algorithmic reasoning). It may not be fully sentient, but it would hopefully be able to do information manipulation tasks in a visible way. For example, one good example is the problem of one-shot "program induction" where you are given a set of input-output examples, and the computer must determine the mapping. That sounds like an ML problem, and usually people just use a NN, which requires lots of data. However, for a set like "hi -> hi", you can probably infer that the mapping just repeats the input. That should be easy for a computer to recognize and suggest. Another good example is pix2code (https://arxiv.org/pdf/1705.07962.pdf). They used a NN to map GUI images to code. What the NN learned can't be transferred easily, but if a more algorithmic approach is able to determine rule-based code that could solve the problem, then one-shot learning (an open problem in AI) would be much easier. 

Basic pipeline: receive input -> annotate -> filter and reason about annotations -> give output

agi attempt
- annotator
  - image
  - text
- reasoning algorithms
  - one-shot program induction

AGI benchmarks
- relation extraction on novel
- mini world of bits (a bunch of computer interaction tasks)
- Raven's Progressive Matrices
- English pseudocode to code (oneshot code translation)
  - has applications to CS education and code generation

# Open

- models
  - squeezenet, u-net, vggnet, deep q learning
- datasets
  - mnist, cifar10, cifar100
  - 6 Facebook, Maluuba, MS COCO, ImageNet, CelebA
- Flask
  - (3h) system which can display images which can be clicked on and send the click information back to the python code
    - start with https://github.com/llSourcell/how_to_deploy_a_keras_model_to_production
- image utils
  - (10m) mp4 video file path to iterable of images
  - (5m) display an image with 1 or 3 colour channels using pyplot
- various
  - (1-3h) plot Matplotlib live (without lagging in Jupyter)
- nltk utils
  - (1h) is_synonym(word1, word2)
  - (30m) is_a(word1, word2) # ie "dog" is a "animal"
  - (?h) migrate corpus datasets into a parsed format
- evaluation metrics
  - (10m) categorical accuracy of 1 output
- web scraping
  - (1h) reddit crawler (adapt from sentdex tutorial https://pythonprogramming.net/streaming-python-reddit-api-wrapper-praw-tutorial/)
  - (1h) imgur crawler
  - (?h) scrapy crawler system
- algorithm migration/implementation
  - (20m) random walk
  - (20m) hill climbing
  - (1h) genetic
  - (?h) tree search with callback objects (eg. chess)
  - theorem provers
    - (?h) FOL theorem prover
    - (?h) predicate logic prover
- pandas-profiling wrapper

# Henri

- rl
  - utils: try_policy(model, env, n_episodes)
  - classic: q learning, dynamic programming, MC, TD-lambda
  - tensorforce migration
- new classes
  - (?h) FileDatasetManager
  - (?h) DataFrameWrapper
  - (?h) Plotting wrapper 2
- (5h) migrate code from https://www.kaggle.com/abhishek/approaching-almost-any-nlp-problem-on-kaggle/
- (2h) sentdex code migration: sqlite wrapper
- (?h) migrate code from Coursera Kaggle course
- ml automation
  - (?h) autosklearn and TPOT wrappers
  - (?h) try_model(algorithm_name_str, dataset_name_str)?
  - (?h) get_good_weights(model, data, hyp_settings, acc_threshold)
  - (?h) get_good_model(data, data_format="numeric") # enumerate over possible models and choose the best
  - (?h) get_feature_importances(data)
  - (?h) evaluation report
  - (?h) plot_patterns for hyperparameters
  - (?h) Experiment Manager
  - (?h) Hyperparameter plan
  - (?h) NN Plots (ie histograms of weights, histograms of weights by layer)
- pytest helpers
  - (10m) myallclose
- data wrangling helpers
  - (5m) migrate ld2dl, dl2ld, ...
  - parsing a log into plottable objects
- full tuple array library
  - (3h) point to batch, batch to list of points, (concat 2 batches), (shape), list_wrap, list_unwrap
  - (8h) DataSet library TODOs (slicing returns a DataSet, rename as DataArrayTuple, handle tuple of lists of arrays, save to hdf5)
- relation extraction library (maybe FRED?)

Done

- (?h) migrate from reusable.py, toreuse.py
  - get_closest_points, DataSet, HyperparameterSearcher, 
  - myconcat, myshuffle, myshape, mysample, mysplit, myadd, myminus
  - messy_get_item, fix_keras_shape, stream_len, fake_data
  - to_one_hot
- (5m) migrate plotting_wrapper.py