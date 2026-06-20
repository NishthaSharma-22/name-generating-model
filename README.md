# name-generating-model

this project is about deisgning bigram and tigram models and a neural network based name generating model.

the focus is to show how diff models can generate text. project uses simple models - bigrams and trigrams before moving to advanced rnn model to show how names are generated.

tech used:
python
pytorch
matplotlib

structure:
names.text: this file contains names used to train the model (obtained from teh US govt's social security website)
model.ipynb: the python notebook where the model is coded

project explained:

names -> learn patterns -> predict next letter -> generate new names

eg. if trained on names like cat, car, can, the model learns that ca -> usually followed by t/r/n. this can generate a new word, cap.

this project uses the exact same logic. it generates one token at a time.

## biagram
a biagram looks at 2 consecutive items. 

eg. consider 'emma'

break it into letter pairs:
e -> m
m -> m
m -> a

these are biagrams

the model counts these and keeps teh probabilities.

if the dataset has names where a->n occurs 30 times and a->r occurs 70 times then probabilites are:
p(n|a)= 0.3
p(r|a)=0.7

so after a, model would most probably choose the letter r (higher prob)

imp: biagram only remembers exactly 1 prev letter.

## trigram 
super similar, just that it looks at 2 prev characters instead of one.

again taking emma, 
em -> m
mm -> a

instead of a->? model thinks ma->?

this is better off in not generating random outputs.

as you might have guessed, trigrams would give better responses compared to bigrams.

---
rnns: (recurrent neural network)
main idea: they remmeber prev info instead of just the last character

rnn has a hidden memory, it remembers all letters making it the best model for name generation