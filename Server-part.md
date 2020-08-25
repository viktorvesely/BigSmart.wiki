## data.py

Used for parsing training data from excel, splitting the data into train and eval data.

## main.py

Flask app

## model.py

This is where the model lives. Since the training of the model is fast (500 utterances will take usually around 4-5s) we decided to retrain the entire model after utterances change (addition, deletion). The model is either trained in bulks through an excel sheet or one by one with front-end.

I decided to store the 10 most recent models in /data/models folder. This has almost no use so far but it may come in handy when somebody would do something really stupid. 

### Model params

Default training params are already provided there. However, the fasttext model comes with hyper-parameters tunning. More on each individual param and hyper-paramters tunning can be found in the fasttext documentation (here)[https://fasttext.cc/docs/en/supervised-tutorial.html].

## train.py

This is a play-file. Only for testing purposes and it can be deleted. It launches an interactive console with a trained model.

## utterances.py

This is the memory of the model. It uses tiniDB with multi-thread plugin. Each utterance is saved into the database in this format {id: (string), utterance: (string), intent: (string)}. Before each training, the database is converted into the fasttext train format which is as follows: "[intent]__label__ [utterance]\n" (e.g. "holiday-info__label__ tell me more about holiday". The intents are also processed to contain only lowercase characters, numbers and "-" char(s). And utterances are lower-cased, stripped of any diacritics and any special character is removed.

