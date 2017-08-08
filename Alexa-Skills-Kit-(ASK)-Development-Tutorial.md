Welcome to the Alexa Skills Kit (ASK) development tutorial.

This wiki aims to describe how to develop Alexa Skills with several languages. I'll point sample custom skills I've made and also Alexa's official tutorials.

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

You've heard some new concepts. Have a look at this quick tutorial from Amazon and get your hands dirty to be familiar with these concepts. [Start building for voice with Alexa](https://developer.amazon.com/alexa-skills-kit/alexa-skill-quick-start-tutorial)