## Sign in to Azure

Sign in to the [Azure portal](https://portal.azure.com) with your Azure account.

## Create a function app

1. From the Azure portal menu or the Home page, select Create a resource.

2. In the New page, select Compute > Function App.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/1.png)

3. Select 'Create'.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/2.JPG)

4. Fill all the details that are mandatory and Click 'Next: Hosting >'

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/3.JPG)

5. Select the options that are provided as the below screenshot and Click 'Next: Monitoring >'

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/4.JPG)

6. If you want to enable App Insights, you can click Yes and proceed by clicking 'Review + Create'

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/5.JPG)

7.Click once again 'Create'

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/6.JPG) 

  

## Deploy function app in Azure
Step 1: Open Visual Studio Code, Navigate to **View=>Command palette or Ctrl+Shift+P**. Type Azure Function, then select **Azure Function: Deploy to Function App**

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/16.png) 

Step 2: After selecting the dropdown **Azure Function: Deploy to Function App**. It will ask you to **Sign in to Azure or Create a Free Azure Account**. Here we need to choose **Sign in to Azure** and it will redirect it to Azure portal for verification and it returns back to Visual Studio code.

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/17.png) 

Step 3: In the next step, Command palette will ask us to choose the Subscription of your Azure Account. Here, we need to select the subscription that has function app created. 

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/18.png) 

Step 4: In the next step, we need to choose a function app that we created in the Azure portal. 

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/19.png) 

Step 5: Successfully deployed in Azure Function App

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/24.JPG) 

Step 6: To execute the Azure Functions web, Copy the URL and paste it in the browser and you will be able to see the below screenshot as an output.

```  
https://pyminiconf.azurewebsites.net/api/ImageClassifier?img=https://raw.githubusercontent.com/AnbuMani27/AzureML-Python-Workshop/master/Resources/TestingImages/dog3.jpg
```  

![alt text](https://github.com/AnbuMani27/AzureML-Python-Workshop/blob/master/Resources/Images/22.JPG) 

Navigate to the Next Document: [Consume the API from a web app.](https://github.com/AnbuMani27/AzureML-Python-Workshop/wiki/Consume-the-API-from-a-web-app)
