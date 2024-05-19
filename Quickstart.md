# Quickstart

### Upload words

The first thing you need to do is upload some words into the database to be quizzed on later.

*Note*

Uploading is an issue currently - it isn't very streamline - but will be easier in future releases.

```
from aprendo, import VerbsDB, RegularVerb

verb = RegularVerb.factory('comer', 'to eat')

verbs = db()

verbs.insert_verbs([verb])

print(verbs.get_all_verbs())
```


### Create a Quiz

```
from aprendo import Quiz

quiz = Quiz()

quiz.test_regular_verbs(1)
```

This will start a command line quiz that will ask for either the spanish or english translation of a random verb in the database. 

Accents are handled if unable to type in your CMD!

**Optional:** Export your answers to a CSV

```
quiz.tracking_to_csv()
```

This will export your quiz to a CSV for you to review, which will be saved in your root dir.

The formatting will be : 

`question,verb,translation,correct?`


That's all for now!

