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

## How JARS uses the AI service?
Google's Gemini AI receives prompts to work on. JARS will generate a prompt that has a predefined structure, embed important details such as the different S&A goals and the grades, then it will send the prompt to Google AI's server. The Google AI server will authenticate the API key to make sure that the sender of the prompt is a registered user. Once done, the server will process the prompt and output an answer or a result. This result is then sent back to the JARS software to be processed so that only the important part, which is the comment, is inserted into the report.
> [!IMPORTANT]
> Always check EACH of the generated comments in the reports! Computers are not as smart as humans because they do not have contextual understanding. They might make silly outputs that are do not make sense. JARS also prints errors into the generated report. So, ALWAYS CHECK THE GENERATED COMMENTS MANUALLY.

# Common Issues with the AI Comment Generator
Now, when you are using AI-generated mode to generate the reports, you might encounter a couple of issues.

## Generated comment does not follow the generic student comment format
There are many ways a generic student comment format can be neglected:
1. Rephrasing results in a comment that is too short:
![image](https://github.com/ravendinata/JARS/assets/61657795/387bb350-7327-44d3-a348-58eebe9cfcc6)
![image](https://github.com/ravendinata/JARS/assets/61657795/6a41b170-959c-4a74-b767-44b6404c9199)
As you can see from the examples above, the comments generated were unreasonably short. This is primarily caused by the prompt to *shorten* a comment that exceeds the maximum comment length. Since these AIs are not actually that smart, when they see the prompt to *shorten* they end up over-compacting the supplied information.
2. Generated content is in the format of a short letter slash memo:
![image](https://github.com/ravendinata/JARS/assets/61657795/fbf00ea3-f35e-4d89-b89d-760141d0c365)
This is not very common but may appear from time to time. Again, AI is not actually that smart and the often fail to understand basic instructions.
3. Generated content sound dialogue-y:
![image](https://github.com/ravendinata/JARS/assets/61657795/6c46f031-3cfa-4aab-a262-0c8607d4f122)
![image](https://github.com/ravendinata/JARS/assets/61657795/315266bb-185c-4523-8cf1-096555b888fa)
![image](https://github.com/ravendinata/JARS/assets/61657795/18a17486-23c0-488a-94f0-97a9b9eb05d1)
Notice that the generated comments use a first person point of view (the usage of you instead of he/she). This is also not very common but may be hard to notice. And frankly, this kind of a comment can actually be used if desired. However, the general rule is to used third person point of view.
4. Erroneous output:
![image](https://github.com/ravendinata/JARS/assets/61657795/a095ea35-089d-424d-9f7d-eeaebe0a32b0)
Notice the multiple occurrence of "Zoe". This is usually just a result of the AI trying to be creative.

### Solution
For all the problems with generated comment, you only have 3 solutions:
1. Keep regenerating the report until a desired comment is generated. 
> Extra Information: AI is built to learn from what they have worked on. Which means, whenever we use the AI service to generate a comment, it will **reward** itself for what it has done. This is called Reinforcement Learning. This may sound beneficial but evidently, whenever it produces the output that we do not desire, it will still reward itself, thinking that it produced the "correct" output and hence it will keep making similar responses in the future when we use similar or same prompts on it. To counter this, forcing the AI to keep regenerating on the exact same prompt will force it to "learn" to generate a different response.
2. Write the comment yourself.
3. Revert back to mapping based comment generation.

## AI comment generator failing or stopping without generating output
The AI service may stop in the middle of processing and produce no output at all due to several reasons. Always check the 1) console log, or 2) the comments generated on the report; to find out what error has happened.

There are generally 2 errors: Server Stop or Generic Error.
When the server stops there are 4 reasons represented by the following stop code:
1. `MAX_TOKENS`: This occurs when the output response exceeds the maximum output token set by JARS. JARS limits this to 200 tokens which is about 200 characters or estimated to be around 85 words. This threshold is kept mildly low to ensure that the AI will not generate responses that are too long to display on the report card.
2. `SAFETY`: When this stop code is emitted, it means that the server stops and refuses to hand the output because the response generated by the AI violates the content safety rules that have been set by JARS.
3. `RECITATION`: This stop code is emitted when the response generated by the AI recites training data, especially copyrighted material which may or may not be publicly disclosable.
4. `OTHER`: This stop code is emitted when the server stops for an unknown reason.

When the error is a generic error, a brief explanation and summary of what happened should be displayed as an output.

### Solution
Generally, regenerating the report will help you fix this. However, if you have tried regenerating the report multiple times an it still fails, contact the developer at [raven.limadinata@jacschool.sch.id](mailto:raven.limadinata@jacschool.sch.id).

## API key error
![image](https://github.com/ravendinata/JARS/assets/61657795/50c4150f-67ed-4631-b753-15bedd5d6806)
API key error can happen due to multiple cases:
1. You are using the pre-supplied API key and the pre-supplied key either becomes obsolete or is revoked by the administrator.
2. You are using the pre-supplied API key and for some reason you accessed the configuration file and made changes that invalidates the pre-supplied API key.
3. You are using your own API key and you revoked the API key on your Google AI Studio dashboard.
4. You are using your own API key and you pasted the API key wrongly (not completely copied, changed something by accident, et cetera).

### Solution
If you have your own API key, try to copy and paste it again from the [Google AI Studio dashboard](https://ai.google.dev/).  
or  
If you use the pre-supplied key, try to get your own API key via the tutorial above, or contact the developer to consult whether a new key needs to be supplied by us or not.