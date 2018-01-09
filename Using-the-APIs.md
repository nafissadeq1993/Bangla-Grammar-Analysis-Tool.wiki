# Analyze a text passage

## URL

http://192.168.18.156:8000/check_article/

## Method

POST

## Body of HTTP request

Raw text data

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

## Screenshot of API usage (created by POSTMAN app)
