### Ktrain top-level API
In order to present a comprehensive toolkit, The Ktrain wrapper exposes various useful functions from the keras API, you can find a list of these  at the bottom of this section.  

The following functions are exposed at a top level *(ie. ktrain.get_predictor)*

#### Predictor Functions:

`get_predictor(model, preproc)`

Parameters:

 -   **model**  (*keras.Model instance*) – A compiled instance of `keras.engine.training.Model`
    
 -   **preproc**  (*TextPreprocessor, ImagePreprocessor or NERPreprocessor*) – 
These instances are returned from the data loading functions in the ktrain vision and text modules:
	 - ktrain.vision.images_from_folder
	 -  ktrain.vision.images_from_csv
	  -	 ktrain.vision.images_from_array
	   - ktrain.text.texts_from_folder
	   - ktrain.text.texts_from_csv
	   - ktrain.text.ner.entities_from_csv
<br>

 `load_predictor(fpath)`
 
 -   **fpath**  (*path to keras.Modal instance*) 
<br>

#### Utility Functions:

`release_gpu_memory(device=0)`

Release GPU memory allocated by Tensorflow
https://stackoverflow.com/questions/51005147/keras-release-memory-after-finish-training-process

Parameters:

 -   **device**  (*CUDA device ID*) – should be the number of the device starting from 0. The device order is determined by the CUDA libraries.

