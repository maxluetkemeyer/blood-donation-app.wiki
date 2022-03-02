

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
	**Code:** `200`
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

</details>

### 1.1.2 Termin buchen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /appointment |
| Methoden | `POST` |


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
	**Code:** `201`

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
	**Code:** `200`
	
WARNUNG/ BUG: Der Response ist bisher noch zusätzlich in eine Liste gekapselt!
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

</details>

### 1.1.4 Termin stornieren

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /appointment_cancel?id=0 |
| Methoden | `GET` |
| URL Parameter | Benötigt: `id=[Integer]` |

* **Erfolgreiche Anfrage:**
	**Code:** `200`
```
successful           
```

</details>

### 1.1.5 FAQ-Fragen anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /faqquestions |
| Methoden | `GET` |


* **JOSN Response:**
	**Code:** `200`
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

</details>

### 1.1.6 Spenderfragen anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /donationquestions |
| Methoden | `GET` |

* **Erfolgreiche Anfrage:**
	**Code:** `200`
```json
{
    "donationQuestions": [
        {
            "id": 0,
            "position": 0,
            "isYesCorrect": false
        },
        ...
    ],
    "donationQuestionTranslations": [
        {
            "id": 0,
            "body": "",
            "language": "",
            "donationQuestion": 0
        },
        ...
    ]
}               
```

</details>

## 2.1 Admin-API

URL für den Websocket: `/websocket`

### 2.1.1 Termin erstellen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `createAppointment` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
{
   "action":"createAppointment",
   "request_id": 0,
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

| | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |

```json
{
    "id": 0,
    "start": "YYYY-MM-DDTHH:mm:SSZ",
    "duration": 15,
    "person": {
        "id": 0,
        "name": "John Doe",
        "birthday": "YYYY-MM-DD",
        "gender": "male",
        "firstDonation": true,
        "telephoneNumber": "123456789"
    },
    "request": {
        "id": 0,
        "created": "YYYY-MM-DDTHH:mm:ss.000000Z",
        "status": "requested"
    }
}
```


</details>

### 2.1.2 Kapazitäten erstellen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `createCapacities` |
| data | `Capacity` |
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
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |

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

### 2.1.3 Spenderfragen erstellen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `createDonationQuestions` |
| data | `DonationQuestion` |
* **JSON Anfrage:**
```json
{
   "action":"createDonationQuestions",
   "request_id":123,
   "data":{
      "translationData":[
         {
            "id":1,
            "body":"Test1",
            "language":"de_DE",
            "donationQuestion":1
         },
         {
            "id":2,
            "head":"Test2",
            "body":"Test2",
            "language":"fr_FR",
            "donationQuestion":2
         }
      ],
      "questionData":[
         {
            "id":1,
            "position":0,
            "isYesCorrect":true
         },
         {
            "id":2,
            "position":1,
            "isYesCorrect":true
         }
      ]
   }
}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |

```json
{
   "errors":[],
   "data":{
      "donationQuestions":[
         {
            "id":1,
            "position":0,
            "isYesCorrect":true
         },
         {
            "id":2,
            "position":1,
            "isYesCorrect":true
         }
      ],
      "donationQuestionTranslations":[
         {
            "id":1,
            "body":"Test1",
            "language":"de_DE",
            "donationQuestion":1
         },
         {
            "id":2,
            "body":"Test2",
            "language":"fr_FR",
            "donationQuestion":2
         }
      ]
   },
   "action":"createDonationQuestions",
   "response_status":201,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.4 FAQ-Fragen erstellen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `createFaqQuestion` |
| data | `FaqQuestion` |
* **JSON Anfrage:**
```json
{
   "action":"createFaqQuestions",
   "request_id":123,
   "data":{
      "translationData":[
         {
            "id":1,
            "head":"Test1",
            "body":"Test1",
            "language":"de_DE",
            "faqQuestion":1
         },
         {
            "id":2,
            "head":"Test2",
            "body":"Test2",
            "language":"fr_FR",
            "faqQuestion":2
         }
      ],
      "questionData":[
         {
            "id":1,
            "position":0
         },
         {
            "id":2,
            "position":1
         }
      ]
   }
}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  
```json
{
   "errors":[],
   "data":{
      "faqQuestions":[
         {
            "id":1,
            "position":0
         },
         {
            "id":2,
            "position":1
         }
      ],
      "faqQuestionTranslations":[
         {
            "id":1,
            "head":"Test1",
            "body":"Test1",
            "language":"de_DE",
            "faqQuestion":1
         },
         {
            "id":2,
            "head":"Test2",
            "body":"Test2",
            "language":"fr_FR",
            "faqQuestion":2
         }
      ]
   },
   "action":"createFaqQuestions",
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

| | |
| ----------- | ----------- |
| action | `getAllAppointments` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
{
   "action":"getAllAppointments",
   "request_id":123
}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  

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

| | |
| ----------- | ----------- |
| action | `getAllCapacities` |
| data | `Capacity` |
* **JSON Anfrage:**
```json
{
   "action":"getAllCapacities",
   "request_id":123
}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  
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

### 2.1.7 Termin bearbeiten
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `updateAppointment` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
{
   "action":"updateAppointment",
   "request_id":123,
   "pk":1,
   "data":{
      "request":{
         "created":"2024-01-01T00:00:00",
         "status":"confirmed"
      }
   }
}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  

```json
{
   "errors":[],
   "data":{
      "faqQuestions":[
         {
            "id":1,
            "position":0
         },
         {
            "id":2,
            "position":1
         }
      ],
      "faqQuestionTranslations":[
         {
            "id":1,
            "head":"Test1",
            "body":"Test1",
            "language":"de_DE",
            "faqQuestion":1
         },
         {
            "id":2,
            "head":"Test2",
            "body":"Test2",
            "language":"fr_FR",
            "faqQuestion":2
         }
      ]
   },
   "action":"createFaqQuestions",
   "response_status":201,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.8 Termin löschen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `deleteAppointment` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
	{
	   "action":"deleteCapacity",
	   "request_id":123,
	   "id":1
	}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |

```json
{
   "errors":[],
   "data":"success",
   "action":"deleteAppointment",
   "response_status":204,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.9 Termine abonnieren
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `subscribe_to_appointment_activity` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
	{
	   "action":"subscribe_to_appointment_activity",
	   "request_id":123
	}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
   "id":4,
   "start":"2022-01-01T12:00:00Z",
   "duration":60,
   "person":{
      "id":2,
      "name":"Websocket Tester",
      "birthday":null,
      "gender":"",
      "firstDonation":false,
      "telephoneNumber":null
   },
   "request":{
      "id":4,
      "created":"2022-03-01T16:41:30.940390Z",
      "status":"pending"
   }
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 2.1.10 Alle FAQ-Fragen abfragen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `getAllFaqQuestions` |
| data | `FaqQuestion` |
* **JSON Anfrage:**
```json
	{
	   "action":"getAllFaqQuestions",
	   "request_id":123
	}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":{
      "faqQuestions":[
         {
            "id":1,
            "position":0
         },
         {
            "id":2,
            "position":1
         }
      ],
      "faqQuestionTranslations":[
         {
            "id":1,
            "head":"Test1",
            "body":"Test1",
            "language":"de_DE",
            "faqQuestion":1
         },
         {
            "id":2,
            "head":"Test2",
            "body":"Test2",
            "language":"fr_FR",
            "faqQuestion":2
         }
      ]
   },
   "action":"getAllFaqQuestions",
   "response_status":200,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>


### 2.1.11 Alle Spenderfragen abfragen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `getAllDonationQuestions` |
| data | `DonationQuestion` |
* **JSON Anfrage:**
```json
	{
	   "action":"getAllDonationQuestions",
	   "request_id":123
	}
```
* **JSON Response:**
  
  
 | | |
| ----------- | ----------- |
| fields | `action, request_id, response_status, errors, data` |
  

  * **Code:** 200 <br />
    **Content:** 
```json
{
   "errors":[],
   "data":{
      "donationQuestions":[
         {
            "id":1,
            "position":0,
            "isYesCorrect":true
         },
         {
            "id":2,
            "position":1,
            "isYesCorrect":true
         }
      ],
      "donationQuestionTranslations":[
         {
            "id":1,
            "body":"Test1",
            "language":"de_DE",
            "donationQuestion":1
         },
         {
            "id":2,
            "body":"Test2",
            "language":"fr_FR",
            "donationQuestion":2
         }
      ]
   },
   "action":"getAllDonationQuestions",
   "response_status":200,
   "request_id":123
}
```
 
* **Fehlermeldung:**



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>



* Statistiken abfragen
=====
* Termine löschen cronjob