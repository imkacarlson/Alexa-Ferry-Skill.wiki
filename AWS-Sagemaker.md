## Below are descriptions of each of the Jupyter Notebooks contained in this file. 

**_These notebooks were run in the cloud in [AWS SageMaker](https://aws.amazon.com/sagemaker/) notebook instances._**

**_In these files that interface with Amazon Web Services my bucket name is not included. I usually have a variable called `bucket_name` or something that in this public repository is redacted to just '`#####`'. If trying to replicate you will need to fill this in with your bucket name._**

### 'DeepAR-JulianSimon-Attempt-1.ipynb' & 'DeepAR_JS_v0.1.ipynb'
Being completely new to SageMaker my plan was to try and follow a previous example and see if I could plug in the ferry data that I had. I found [this example](https://medium.com/@julsimon/predicting-world-temperature-with-time-series-and-deepar-on-amazon-sagemaker-e371cf94ddb5) by [Julien Simon](https://twitter.com/julsimon). These notebooks outlines my attempts to follow what he did.

### 'DeepAR_AE.ipynb'
_'AE' stands for 'Amazon Example'_

AWS provides an example of how to use SageMaker to forecast synthetic data. This example is ultimately what I ended up using to create my final model. I plugged in the ferry data I had and was able to train the same model they created on my data.