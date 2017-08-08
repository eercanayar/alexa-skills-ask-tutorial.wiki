Welcome to the Alexa Skills Kit (ASK) development tutorial.

This wiki aims to describe how to develop Alexa Skills with several languages. I'll point sample custom skills I've made and also Alexa's official tutorials. You also see my learning path with skill repos I've shared.

Let's start.

## Step 0: Learn how things work

First, have a look at how Alexa custom skills work. If we summarize the flow;
* **Create an Alexa Skill** on [Alexa developer portal](https://developer.amazon.com/login.html)
* **Define essential details about your skill**, like
- Skill name: _will appear on Alexa Skill Store_
- Invoke word: _user (or just you?) will use this word to start the skill_
- Essential config like Enabling linked account feature or defining the skill as a video skill or an audio skill. _(We'll talk about linked account skills later, but here is a tip; will your app post tweets from the same account if it has a capability to tweet? )_
* **Define your skill's interaction model**: Basically, teach to Alexa that your dialog flow. Which words match to main roles of your skill, which of the words are just parameters, which are just changeable or unnecessary.
* **Config your skill's service enpoints.** Will it connect to your HTTPS enpoint or an Amazon Lambda function.
* **Prepare your skill's software** which send JSON responses to JSON requests comes from Alexa skill. Every time you use your skill, an JSON request comes to your Alexa Skill and waits a response immediately. Async is not possible. (for now at least) This JSON format is defined by Amazon and they're very strict about it. If you want to certificate your skill and publish on Alexa Skills Store, this'll be your headache.

You've heard some new concepts. Have a look at this quick tutorial from Amazon and get your hands dirty to be familiar with these concepts; [Start building for voice with Alexa](https://developer.amazon.com/alexa-skills-kit/alexa-skill-quick-start-tutorial)

***
You'll see intentSchema.json and Utterances.txt files in every alexa skill repo I've shared. These contain Intent Schama and Example Utterances data which you need to define in Alexa development portal. You can understand what the skill does exactly by just reading these two files.
***

## Step 1: Simple Exchange Calculator Skill with Nodejs

Repo: [eercanayar/alexa-skill-exchange-calculator](https://github.com/eercanayar/alexa-skill-exchange-calculator)

This was my first Alexa Skill. Just think like a Hello World thing. I aimed to see what happens when you connect a HTTP endpoint and retrieve data from there in the Alexa skill. Shortly, it calculates EUR/USD to TRY exchange of your input to Alexa. 

```
calculateExchange exchange {Amount} {Currency} 
calculateExchange calculate {Amount} {Currency} 
calculateExchange convert {Amount} {Currency} 
```

This skill uses hard coded JSON input and outputs. So, there is no alexa-sdk here. I've realized later that this is legacy, noone recommends it. You can't pass Alexa Certifications with non-alexa-sdk code. Somehow, I found this as an example from old tutorials. It works well, but continue with alexa-sdk just like me.

## Step 2: Simple Exchange Calculator Skill with NodeJs + Alexa-SDK

Repo: [eercanayar/alexa-skill-exchange-calculator-sdk](https://github.com/eercanayar/alexa-skill-exchange-calculator-sdk)

This is the alexa-sdk version of previous skill. There is lots of advantages of using alexa-sdk to handle json requests-reponses. The most important of them is debugging. Maybe you have noticed that you're uploading your code to Amazon Lambda with a zip file and done. You can just see console logs and outputs after runtime. But debugging is vital because we'll not develop just simple exchange calculator apps. Follow [this cool tutorial](https://developer.amazon.com/blogs/post/Tx24Z2QZP5RRTG1/new-alexa-technical-tutorial-debugging-aws-lambda-code-locally) to debug your code from remote with Visual Studio Code. Simply, you'll authorize your Amazon account on your development environment, put your input.json which copied from Alexa developer portal's Test section and debug it.

Utterances and Intent Schemas are same, because this is the same skill as I said.

