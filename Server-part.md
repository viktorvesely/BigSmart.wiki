## data.py

Used for parsing training data from excel, splitting the data into train and eval data.

## main.py

Flask app

## model.py

This is where the model lives. Since the training of the model is fast (500 utterances will take usually around 4-5s) we decided to retrain the entire model after utterances change (addition, deletion). The model is either trained in bulks through an excel sheet or one by one with front-end.

### Model params

Default training params are already provided there. However, the fastttext model comes with hyper-parameters tunning. More on each individual param and hyper-paramters tunning can be found in the fasttext documentation (here)[https://fasttext.cc/docs/en/supervised-tutorial.html].

