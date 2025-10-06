# Dental-Diagnosis-and-Treatment-Web-App
A simple interface communicating with an AI model that diagnosis and suggests treatments for tooth using radiograph images.

# 1. API
The API was deployed using docker and Hugging Face Spaces (Free Tier). You can find the code for the API and model inference in this [Hugging Face Repo](https://huggingface.co/spaces/Kareem-404/Tooth-Diagnosis-and-Treatment-Framework).

# 2. Inference
You can use this endpoint to apply inference: 
```
https://Kareem-404-Tooth-Diagnosis-and-Treatment-Framework.hf.space/inference
``` 

You can check the documentation using the `./docs` endpoint. Simply, a POST request is sent where the images are in body's form-data where key is `image_files` and and value is the images.

# 3. Model
To access the model files, please using the following link:
```
https://huggingface.co/Kareem-404/dental-diagnosis-and-treatment/tree/main
```
# P.S
This Project was part of a research project. For more information, please visit this [github repo](https://github.com/akvnn/guiding-neural-nets)
