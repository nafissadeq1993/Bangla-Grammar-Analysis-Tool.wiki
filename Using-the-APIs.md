# Check correctness of text passage

## URL

http://192.168.18.156:8000/check_article/

## Method

POST

## Body of HTTP request

Raw unicode text

## Sample Call

```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/check_article/',
      data: "১৭ ম্যাচের ৮টিতেই পয়েন্ট হারানোর পর রিয়াল মাদ্রিদের মতো দলের কোচের পক্ষে মাথা ঠান্ডা রাখা একটু কঠিন"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response

Returns a map where each wrong sentence will be a key and corresponding value will contain error type and possible suggestion for correct sentences

```
{
   
    " নইলে কি আর পরশু রাতে সেল্টা ভিগোর সঙ্গে ২-২ ড্রয়ের পর বলেন, ‘আমরা সবাই ক্ষুব্ধ, সবচেয়ে বেশি রেগে আছি আমি": {
        "UntaggedWordList": [
            "পরশু",
            "২-২"
        ],
        "errorType": "Unknown parts of speech in text",
        "correctness": "Incorrect",
        "suggestionList": []
    },
    "একটি-দুটি ম্যাচে পয়েন্ট হারালে না হয় মেজাজ ঠিক রাখা যায়": {
        "UntaggedWordList": [
            "ম্যাচে"
        ],
        "errorType": "Unknown parts of speech in text",
        "correctness": "Incorrect",
        "suggestionList": []
    },
    " জিনেদিন জিদানও তাই মেজাজ হারালেন": {
        "UntaggedWordList": [],
        "errorType": "Wrong combination of parts of speech",
        "correctness": "Incorrect",
        "suggestionList": []
    }
}
```

## Screenshot of API usage (created by POSTMAN app)

[[images/check_article.png]]

# Checking correctness of a sentence

## URL
http://192.168.18.156:8000/check_sentence/

## Method

POST

## Body

Raw unicode text

## Sample Call

```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/check_sentence/',
      data: "১৭ ম্যাচের ৮টিতেই পয়েন্ট হারানোর পর রিয়াল মাদ্রিদের মতো দলের কোচের পক্ষে মাথা ঠান্ডা রাখা একটু কঠিন"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response

Returns "Correct" or "Incorrect"

## Screenshot of API usage (created by POSTMAN app)

[[images/check_sentence.png]]

# Get list of wrong sentences in a passage

## URL
http://192.168.18.156:8000/wrong_sentence_list/

## Method
POST

## Body of HTTP request
Raw unicode text

## Sample call

```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/wrong_sentence_list/',
      data: "১৭ ম্যাচের ৮টিতেই পয়েন্ট হারানোর পর রিয়াল মাদ্রিদের মতো দলের কোচের পক্ষে মাথা ঠান্ডা রাখা একটু কঠিন"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns a list containing all wrong sentences in the text

```
[
    "একটি-দুটি ম্যাচে পয়েন্ট হারালে না হয় মেজাজ ঠিক রাখা যায়",
    " ১৭ ম্যাচের ৮টিতেই পয়েন্ট হারানোর পর রিয়াল মাদ্রিদের মতো দলের কোচের পক্ষে মাথা ঠান্ডা রাখা একটু কঠিন বৈকি",
    " জিনেদিন জিদানও তাই মেজাজ হারালেন",
    " নইলে কি আর পরশু রাতে সেল্টা ভিগোর সঙ্গে ২-২ ড্রয়ের পর বলেন, ‘আমরা সবাই ক্ষুব্ধ, সবচেয়ে বেশি রেগে আছি আমি",
    "’ \n"
]

```

## Screenshot of API usage (created by POSTMAN app)
[[images/wrong_sentence_list.png]]

# Get suggestions for a sentence if it is incorrect

## URL
http://192.168.18.156:8000/sentence_suggestion/

## Method
POST

## Body of HTTP request
Raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/sentence_suggestion/',
      data: "১৭ ম্যাচের ৮টিতেই পয়েন্ট হারানোর পর রিয়াল মাদ্রিদের মতো দলের কোচের পক্ষে মাথা ঠান্ডা রাখা একটু কঠিন"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```
## Response
Returns a list of suggestions for sentence if it is wrong

## Screenshot of API usage (created by POSTMAN app)
[[images/sentence_suggestion.png]]

# Add a sentence to POS tagged dataset
## URL
http://192.168.18.156:8000/add_tagged_sentence/

## Method
POST

## Body of HTTP request
Parts of speech tagged sentence as raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/add_tagged_sentence/',
      data: "সে\PRO ভালো\JJ ছেলে\NC"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns success or failure message

## Screenshot of API usage (created by POSTMAN app)
[[images/add_tagged_sentence.png]]

# Add an untagged sentence to database
## URL
http://192.168.18.156:8000/add_untagged_sentence/

## Method
POST

## Body of HTTP request
Sentence as raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/add_untagged_sentence/',
      data: "সে ভালো ছেলে"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns success or failure message

## Screenshot of API usage (created by POSTMAN app)
[[images/add_untagged_sentence.png]]


# Add an untagged text passage to database
## URL
http://192.168.18.156:8000/add_untagged_article/

## Method
POST

## Body of HTTP request
Raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/add_untagged_article/',
      data: "সে ভালো ছেলে । গরু ঘাস খায় । পাখি আকাশে উড়ে ।"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns success or failure message

## Screenshot of API usage (created by POSTMAN app)
[[images/add_untagged_article.png]]

# Counting frequency of a particular word in corpus
## URL
http://192.168.18.156:8000/get_word_frequency/

## Method
POST

## Body of HTTP request
Raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/get_word_frequency/',
      data: "করে"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns the frequency of word in corpus

```
Word 'করে' found 311 times in the corpus
```

## Screenshot of API usage (created by POSTMAN app)
[[images/get_word_frequency.png]]

# Counting POS frequency distribution of a particular word in corpus
## URL
http://192.168.18.156:8000/get_pos_frequency/

## Method
POST

## Body of HTTP request
Raw unicode text

## Sample call
```
$http({

      method: 'POST',
      url: 'http://192.168.18.156:8000/get_pos_frequency/',
      data: "করে"

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

```

## Response
Returns the POS frequency distribution of word in corpus

```
{
    "MAIN VERB": 254,
    "OTHER PARTICLES": 2,
    "COMMON NOUN": 1,
    "POSTPOSITION": 54
}
```

## Screenshot of API usage (created by POSTMAN app)
[[images/get_pos_frequency.png]]

# Get next untagged sentence from database

## URL
http://192.168.18.156:8000/get_untagged_sentence/

## Method
GET

## Body of HTTP request
N/A

## Sample call
$http({

      method: 'GET',
      url: 'http://192.168.18.156:8000/get_untagged_sentence/'

    }).then(function successCallback(response) {

      //do stuff

    }, function errorCallback(response) {

      //do stuff

    });

## Response
Returns the next untagged sentence from database

## Screenshot of API usage (created by POSTMAN app)

[[images/get_untagged_sentence.png]]