In order to modify the `ImageClassifier` function to classify an image based on its contents, you can use a pre-built TensorFlow model that was trained with and exported from Azure Custom Vision Service. 

Note: To build your own model using the free tier of the Custom Vision Service, follow the instructions in the [sample project repository](https://github.com/Azure-Samples/functions-python-tensorflow-tutorial/blob/master/train-custom-vision-model.md).
 
1. Clone this project and verify that the *ImageClassifier* folder contains files named *model.pb*, *labels.txt* and *predict.py*.  

2. In the next step, open */requirements.txt* in a text editor. Add the following dependencies and save the file.

    ```txt
    tensorflow==1.14
    Pillow
    requests
    ```   

3. Run the following command in the *start* folder to install the dependencies. 

    ```
    pip install --no-cache-dir -r requirements.txt
    ```
    
## Update the function to run predictions

1. Open *ImageClassifier/\_\_init\_\_.py* in a Visual Studio code and add the following lines after the existing `import` statements to import the standard JSON library and the *predict* helpers. Replace the entire contents of the `main` function with the following code:

```import logging
import azure.functions as func
import json
# Import helper script
from .predict import predict_image_from_url
def main(req: func.HttpRequest) -> func.HttpResponse:
    image_url = req.params.get('img')
    logging.info('Image URL received: ' + image_url)
    results = predict_image_from_url(image_url)
    headers = {
        "Content-type": "application/json",
        "Access-Control-Allow-Origin": "*"
    }
    return func.HttpResponse(json.dumps(results), headers = headers)
```

2. This function receives an image URL in a query string parameter named `img`. It then calls `predict_image_from_url` from the helper library to download and classify the image using the TensorFlow model. The function then returns an HTTP response with the results. 
 
3. Once the dependencies are installed. Start the local function host again with `func start` command. 

   In a browser, open the following URL to invoke the function with the URL of a dog image and confirm that the returned JSON classifies the image as a dog.

    ```
    http://localhost:7071/api/ImageClassifier?img=https://raw.githubusercontent.com/AnbuMani27/AzureML-Python-Workshop/master/Resources/TestingImages/dog3.jpg
    ```   
###Output:-
 
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/23.JPG)

Navigate to next page: [Build a serverless HTTP API for classifying an image as containing a dog or a cat](https://github.com/AnbuMani27/AzureML-Python-Workshop/wiki/Build-a-serverless-HTTP-API-for-classifying-an-image)
