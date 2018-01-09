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

