Weitere Informationen zum Backend<br>
Updates/Issues mit docker etc.


# 1. Endpunkte

Dokumentation Endpunkte

## 1.1 User-API

### 1.1.1 Freie Termine anzeigen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /appointments?date=YYYY-MM-DD |
| Methoden | `GET` |
| URL Parameter | Benötigt: `date=[dateField]` |

* **JSON Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[{

        "start": "2022-02-15T12:00:00",
        "duration": 60
    },
    {
        "start": "2022-02-15T12:00:00",
        "duration": 60
    },
    {
        "start": "2022-02-15T12:00:00",
        "duration": 60
    }
]             
```

 
* **Fehlermeldung:**


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.2 Termin buchen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /appointment |
| Methoden | `POST` |
| URL Parameter |  |


* **JSON Anfrage:**
```json
 {
    "id": 1,
    "start": "2022-02-15T12:00:00Z",
    "duration": 60,
    "person": {
        "id": 1,
        "name": "Max Mustermann",
        "birthday": "2000-01-01",
        "gender": "male",
        "firstDonation": true,
        "telephoneNumber": "123456"
    },
    "request": {
        "id": 1,
        "created": "2022-02-15T11:57:13.094841Z",
        "status": "requested"
    }
}
```

* **JSON Response:**
  

  * **Code:** 201 <br />
    **Content:** 
```json
{
    "id": 1,
    "start": "2022-02-15T12:00:00Z",
    "duration": 60,
    "person": {
        "id": 1,
        "name": "Max Mustermann",
        "birthday": "2000-01-01",
        "gender": "male",
        "firstDonation": true,
        "telephoneNumber": "123456"
    },
    "request": {
        "id": 1,
        "created": "2022-02-15T11:57:13.094841Z",
        "status": "requested"
    }
}
```

 
* **Fehlermeldung:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** 
```json
{
    "error": "HTTP_400_BAD_REQUEST",
    "message": "du bist ein schlingel"
}
```

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.3 Terminstatus anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /appointment_status?id=0 |
| Methoden | `GET` |
| URL Parameter | Benötigt: `id=[Integer]` |

* **JSON Response:**
  

  * **Code:** 200 <br />
    **Content:** 
ACHTUNG/ BUG: Der Response ist bisher in eine Liste gekapselt!
```json

{
    "id": 1,
    "request": {
        "id": 1,
        "created": "2022-02-15T11:57:13.094841Z",
        "status": "requested"
    }
}

```

 
* **Fehlermeldung:**


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.4 Termin stornieren

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /donationquestions |
| Methoden | `GET` |
| URL Parameter |  |

* **Erfolgreiche Anfrage:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[{ "TODO": "TODO"}]             
```



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.5 FAQ-Fragen anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /faqquestions |
| Methoden | `GET` |
| URL Parameter |  |


* **JOSN Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
    "faqQuestions": [
        {
            "id": 0,
            "position": 0
        },
        ...
    ],
    "faqQuestionTranslations": [
        {
            "id": 0,
            "head": "",
            "body": "",
            "language": "",
            "faqQuestion": 0
        },
        ...
    ]
}           
```



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.6 Spenderfragen anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /donationquestions |
| Methoden | `GET` |
| URL Parameter |  |

* **Erfolgreiche Anfrage:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[{ "TODO": "TODO"}]             
```



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

## 2.1 Admin-API

URL für den Websocket: /websocket

### 2.1.1 Termine erstellen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"createAppointment",
   "request_id":123,
   "data":{
      "start":"2022-01-11T12:00:00Z",
      "duration":60,
      "person":{
         "name":"Websocket Tester",
         "birthday":null,
         "gender":""
      }
   }
}
```

* **JSON Response:**
  

  * **Code:** 201 <br />
    **Content:** 
```json
{
    "id": 1,
    "start": "2022-02-15T12:00:00Z",
    "duration": 60,
    "person": {
        "id": 1,
        "name": "Max Mustermann",
        "birthday": "2000-01-01",
        "gender": "male",
        "firstDonation": true,
        "telephoneNumber": "123456"
    },
    "request": {
        "id": 1,
        "created": "2022-02-15T11:57:13.094841Z",
        "status": "requested"
    }
}
```
 
* **Fehlermeldung:**

* **Code:** 400 BAD REQUEST <br />
    **Content:** 
```json
{
   "errors":[],
   "data":{
      "error":"HTTP_400_BAD_REQUEST",
      "message":"du bist ein schlingel"
   },
   "action":"createAppointment",
   "response_status":400,
   "request_id":123
}
```


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.2 Kapazitäten erstellen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"createCapacities",
   "request_id":123,
   "data":[
      {
         "start":"2022-01-01T12:00:00",
         "duration":180,
         "slots":30
      },
      {
         "start":"2022-01-01T14:00:00",
         "duration":120,
         "slots":10
      }
   ]
}
```

* **JSON Response:**
  

  * **Code:** 201 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":[
      {
         "id":3,
         "start":"2022-01-01T12:00:00Z",
         "duration":180,
         "slots":30
      },
      {
         "id":4,
         "start":"2022-01-01T14:00:00Z",
         "duration":120,
         "slots":10
      }
   ],
   "action":"createCapacities",
   "response_status":201,
   "request_id":123
}
```
 
* **Fehlermeldung:**


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.3 Übersetzung für Spenderfrage erstellen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"createDonationQuestionTranslations",
   "request_id":123,
   "data":[
      {
         "head":"Test1",
         "body":"Test1",
         "language":"de_DE",
         "donationQuestion":{
            "position":0,
            "isYesCorrect":true
         }
      },
      {
         "head":"Test2",
         "body":"Test2",
         "language":"de_DE",
         "donationQuestion":{
            "position":1,
            "isYesCorrect":false
         }
      }
   ]
}
```

* **JSON Response:**
  

  * **Code:** 201 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":[
      {
         "id":1,
         "head":"Test1",
         "body":"Test1",
         "language":"de_DE",
         "donationQuestion":{
            "id":1,
            "position":0,
            "isYesCorrect":true
         }
      },
      {
         "id":2,
         "head":"Test2",
         "body":"Test2",
         "language":"de_DE",
         "donationQuestion":{
            "id":2,
            "position":1,
            "isYesCorrect":false
         }
      }
   ],
   "action":"createDonationQuestionTranslations",
   "response_status":201,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.4 Übersetzung für FAQ-Frage erstellen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"createFaqQuestionTranslations",
   "request_id":123,
   "data":[
      {
         "head":"Test1",
         "body":"Test1",
         "language":"de_DE",
         "faqQuestion":{
            "position":0
         }
      },
      {
         "head":"Test2",
         "body":"Test2",
         "language":"de_DE",
         "faqQuestion":{
            "position":1
         }
      }
   ]
}
```

* **JSON Response:**
  

  * **Code:** 201 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":[
      {
         "id":1,
         "head":"Test1",
         "body":"Test1",
         "language":"de_DE",
         "faqQuestion":{
            "id":1,
            "position":0
         }
      },
      {
         "id":2,
         "head":"Test2",
         "body":"Test2",
         "language":"de_DE",
         "faqQuestion":{
            "id":2,
            "position":1
         }
      }
   ],
   "action":"createFaqQuestionTranslations",
   "response_status":201,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.5 Alle Termine anzeigen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"getAllAppointments",
   "request_id":123
}
```

* **JSON Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
   "errors":[
      
   ],
   "data":[
      {
         "id":1,
         "start":"2022-02-15T12:00:00Z",
         "duration":60,
         "person":{
            "id":1,
            "name":"Max Mustermann",
            "birthday":"2000-01-01",
            "gender":"male",
            "firstDonation":true,
            "telephoneNumber":"123456"
         },
         "request":{
            "id":1,
            "created":"2022-02-15T11:57:13.094841Z",
            "status":"requested"
         }
      }
   ],
   "action":"getAllAppointments",
   "response_status":200,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.6 Alle Kapazitäten anzeigen
<details>
<summary> Details </summary>


* **JSON Anfrage:**
```json
{
   "action":"getAllCapacities",
   "request_id":123
}
```

* **JSON Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":[
      {
         "id":3,
         "start":"2022-01-01T12:00:00Z",
         "duration":180,
         "slots":30
      },
      {
         "id":4,
         "start":"2022-01-01T14:00:00Z",
         "duration":120,
         "slots":10
      }
   ],
   "action":"getAllCapacities",
   "response_status":200,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>
