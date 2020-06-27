
Step 1: Open Visual Studio Code, Navigate to  **View=>Command palette** or **Ctrl+Shift+P**. Type Azure Function, then select **Azure Function: Create New Function** 
    
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/7.png)

Step 2: After selecting the dropdown **Azure Function: Create New Function**. It will ask you to Create New Project or Existing Project. Here we need to choose **Create New Project** and select a **file path** to save the project.
 
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/8.png)
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/9.png)

Step 3: In the next step, Command palette will ask us to choose the language for function app. We need to select **Python** as language from the dropdown and the python version should be **py 3.7.4**.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/10.png)
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/11.png)

Step 3: In the next step, Command palette will ask us to choose the language for function app. We need to select **Python** as language from the dropdown and the python version should be **py 3.7.4**.

Step 4: In the next step, we need to choose a template for the Azure function. For this demo, we are choosing the template name as **HTTP trigger**. Followed by Function App Name and select the Authorization Level as **Anonymous**.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/12.png)
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/13.png)
![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/14.png)

Step 5: To execute the Azure Functions locally, in the terminal, Run **func start** and you will get an HTTP endpoint. Copy the URL and paste it in the browser and you will be able to see the below screenshot as an output.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/21.JPG)

Navigate to the Next Document: [Import a custom TensorFlow machine learning model into a function app.](https://github.com/AnbuMani27/AzureML-Python-Workshop/wiki/Import-a-custom-TensorFlow-machine-learning-model-into-a-function-app)