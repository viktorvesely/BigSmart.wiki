# Hello there!

So you have been assigned to continue on this project for Slovenska Sporitelna. Here I will present you a little bit of information about the project in general and each individual time. Since the project was cancelled the code here is working but it's not pretty and is missing tests (it will be a wild ride for you).

I also made a general overview of the project in flow-diagram take a look at it here: (hopefully, I won't forget to post the link here hihi)

# Overview of the BigSmart (BigBrain part)

The brain of the project is located here. It is a Flask server with Fasttext AI included. The server is responsible for converting the user text (from the chat window) to intents

### Intent

Intent is a unique token (e.g. "holiday_info") that represents one interaction with the chatbot. Intent can have multiple user utterances. So taking the example "holiday_info" can be represented by user msg "How much holiday do I get?" or "Tell me more about my holiday options.".

### Utterance

Utterance is a user msg usually from the chat window or from the training data (plain text).  

Thus, this model can be represented as a function f(x) -> y, where x is an utterance (string) and y is an object containing the appropriate intent (string) and the model confidence (number (0,1]) in that intent.

More information about individual files can be found in other wiki pages.

