# Project Setup
* Download and unzip the code
* Install Python
* Inside the project folder 
 * Open `requirements.txt` delete the line containing `tensorflow_gpu` 
 * Open a command line or terminal terminal and install the following: 
   * `pip install pillow`
   * `pip install SciPy`
   * `pip install tensorflow-gpu`
* *Optional:* If you have a Nvidia GPU install the [CUDA Toolkit](https://developer.nvidia.com/CUDA-toolkit). Installing the toolkit will allow using the GPU to train the model which will significantly speed up training. 
* Download [gridded dataset](https://github.com/aiformankind/lets-stop-wildfires-hackathon/blob/master/wildfire_smoke_challenge_1B.md)
* Copy the smoke files to the project folder inside train/smoke/
* Copy the non-smoke files to the project folder inside train/no_smoke/

# Suggestions 
* Be careful when training a new model. 
  * Before training a new model copy the old one the the bak folder. Rename it to something unique. Datetime can be used. For example smoke_classifier.model.20210115_1730 
  * Before training delete the old classifier from the root of the project folder. Leaving the model can cause an error when the software tries to write the new model to the folder