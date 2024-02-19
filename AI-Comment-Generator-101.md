With the release of JARS v1.2.0, a new feature which uses an AI-LLM (Artificial Intelligence Large Language Model) to generate comments for students have been added. Over the past year or two, the use of AI has been skyrocketing especially due to the leverage that ChatGPT brings to the AI space. Despite that, most people are using AI in a generic way and they often do not understand the workings and how to optimize the usage of AI.

In this article, various aspects of the JARS AI Comment Generator feature will be discussed. We will go through the steps on what the program is doing behind the scenes, common issues that you might face, and how to tackle the issues when it arises.

# The brains of the operation
JARS uses a free, publicly accessible LLM API developed by Google called **Gemini AI**. These services generally require authentication using something called an *API Key*. In JARS, an API Key has been pre-supplied for you. **HOWEVER**, free API keys are generally limited. The pre-supplied API key has a maximum request limit of 60 per minute. Hence, it is recommended for you to supply your own API key to get the best experience.

## How to supply my own API key?
1. Head over to [ai.google.dev](https://ai.google.dev/)
2. Then click on the "Get API key in Google AI Studio" button
3. Sign in with your Google account
4. Once you sign in, you should see a page similar to this. Click on the "Get API key" button.
![image](https://github.com/ravendinata/JARS/assets/61657795/82f76e67-3b38-41e1-a4f2-f25f72dd4a95)
5. On this page, click on "Create API key".  
![image](https://github.com/ravendinata/JARS/assets/61657795/6aa37873-549a-44fb-86ad-90e9913c02f9)
6. Then click "Create API key in new project".  
![image](https://github.com/ravendinata/JARS/assets/61657795/1cd295e1-bb57-405e-b62a-7f74deec7b84)
7. Once done, you will be given a new API key. Copy this key and save it properly.
![image](https://github.com/ravendinata/JARS/assets/61657795/db564c19-d11d-4576-82c8-f621b025a8a7)
8. Using your file explorer, open the following folder: `C:\Program Files (x86)\JARS\` then open the file `config.json`
9. When the file is opened, replace the value for `genai_api_key`. Don't forget to include **one** set of quotation marks.  
Example:
`genai_api_key = "AIzaSyBBnP0ekKZH5OgcmrsUVWlwxvr........."`
10. Save the file and restart JARS if you have JARS open.

With configuration out of the way, let's discuss more about the usage of the feature.
The feature is accessible on the Report Generator module in the JARS software.
To use the feature, you should select the *AI-generated* option for the Comment Generator Mode.
![image](https://github.com/ravendinata/JARS/assets/61657795/47f056d4-3a4d-4bfb-a00e-3a9be449a2a8)
Once selected, you can just start the report processing by clicking on the "Generate" button.

## Common Issues with the AI Comment Generator
Now, when you are using AI-generated mode to generate the reports, you might encounter a couple of issues.
1. Generated comment does not follow the generic student comment format
2. AI comment generator failing or stopping without generating output
3. API key error