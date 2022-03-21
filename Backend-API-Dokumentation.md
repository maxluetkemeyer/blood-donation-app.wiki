# Backend API Dokumentation

## Inhaltsverzeichnis

- [Backend API Dokumentation](#backend-api-dokumentation)
  - [Inhaltsverzeichnis](#inhaltsverzeichnis)
- [1. Endpunkte](#1-endpunkte)
  - [1.1 User-API](#11-user-api)
    - [1.1.1 Freie Termine anzeigen](#111-freie-termine-anzeigen)
    - [1.1.2 Termin buchen](#112-termin-buchen)
    - [1.1.3 Terminstatus anzeigen](#113-terminstatus-anzeigen)
    - [1.1.4 Termin stornieren](#114-termin-stornieren)
    - [1.1.5 FAQ-Fragen anzeigen](#115-faq-fragen-anzeigen)
    - [1.1.6 Spenderfragen anzeigen](#116-spenderfragen-anzeigen)
  - [1.2 Admin-API](#12-admin-api)
    - [1.2.1 Termin erstellen](#121-termin-erstellen)
    - [1.2.2 Kapazitäten erstellen](#122-kapazitäten-erstellen)
    - [1.2.3 Spenderfragen erstellen](#123-spenderfragen-erstellen)
    - [1.2.4 FAQ-Fragen erstellen](#124-faq-fragen-erstellen)
    - [1.2.5 Alle Termine anzeigen](#125-alle-termine-anzeigen)
    - [1.2.6 Alle Kapazitäten anzeigen](#126-alle-kapazitäten-anzeigen)
    - [1.2.7 Termin bearbeiten](#127-termin-bearbeiten)
    - [1.2.8 Termin löschen](#128-termin-löschen)
    - [1.2.9 Neue Termine abfragen](#129-neue-termine-abfragen)
    - [1.2.10 Alle FAQ-Fragen abfragen](#1210-alle-faq-fragen-abfragen)
    - [1.2.11 Alle Spenderfragen abfragen](#1211-alle-spenderfragen-abfragen)
    - [1.2.12 Statistik abfragen](#1212-statistik-abfragen)
    - [1.2.12 Cronjob](#1212-cronjob)

# 1. Endpunkte

Auf dieser Seite sind alle Endpunkte des Backends dokumentiert. 

 > Das Git Repository des Backends finden sie [hier](https://github.com/Deebronee/Blooddonation-backend)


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
    "start": "2022-02-15T12:00:00",
    "duration": 60,
    "person": {
        "name": "Max Mustermann",
        "birthday": "2000-01-01",
        "gender": "male",
        "firstDonation": true,
        "telephoneNumber": "123456"
    }
}
```

* **JSON Response:**
	**Code:** `201`

```json
{
    "id": 1,
    "start": "2022-02-15T12:00:00",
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
        "created": "2022-02-15T11:57:13.094841",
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
| URL Parameter | Benötigt: `id=[Integer]` vom Termin |

* **JSON Response:**
	**Code:** `200`
	
WARNUNG/ BUG: Der Response ist bisher noch zusätzlich in eine Liste gekapselt!
```json

{
    "id": 1,
    "request": {
        "id": 1,
        "created": "2022-02-15T11:57:13.094841",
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

## 1.2 Admin-API

URL für den Websocket: `/websocket`

### 1.2.1 Termin erstellen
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
      "start":"2022-01-11T12:00:00",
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
    "start": "YYYY-MM-DDTHH:mm:SS",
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
        "created": "YYYY-MM-DDTHH:mm:ss.000000",
        "status": "requested"
    }
}
```


</details>

### 1.2.2 Kapazitäten erstellen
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
         "start":"2022-01-01T12:00:00",
         "duration":180,
         "slots":30
      },
      {
         "id":4,
         "start":"2022-01-01T14:00:00",
         "duration":120,
         "slots":10
      }
   ],
   "action":"createCapacities",
   "response_status":201,
   "request_id":123
}
```
 


</details>

### 1.2.3 Spenderfragen erstellen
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
 


</details>

### 1.2.4 FAQ-Fragen erstellen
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
 


</details>

### 1.2.5 Alle Termine anzeigen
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
   "errors":[],
   "data":[
      {
         "id":1,
         "start":"2022-02-15T12:00:00",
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
            "created":"2022-02-15T11:57:13.094841",
            "status":"requested"
         }
      }
   ],
   "action":"getAllAppointments",
   "response_status":200,
   "request_id":123
}
```
 

</details>

### 1.2.6 Alle Kapazitäten anzeigen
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
         "start":"2022-01-01T12:00:00",
         "duration":180,
         "slots":30
      },
      {
         "id":4,
         "start":"2022-01-01T14:00:00",
         "duration":120,
         "slots":10
      }
   ],
   "action":"getAllCapacities",
   "response_status":200,
   "request_id":123
}
```
</details>

### 1.2.7 Termin bearbeiten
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
   "data":{
      "id":1,
      "request":{
         "created":"2024-01-01T00:00:00",
         "status":"accepted"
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
      "id":1,
      "start":"2022-01-01T12:08:00",
      "duration":10,
      "person":{
         "id":1,
         "name":"Test",
         "birthday":"2022-03-03",
         "gender":"",
         "firstDonation":true,
         "telephoneNumber":""
      },
      "request":{
         "id":1,
         "created":"2024-01-01T00:00:00",
         "status":"accepted"
      }
   },
   "action":"updateAppointment",
   "response_status":200,
   "request_id":123
}
```
 

</details>

### 1.2.8 Termin löschen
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
 

</details>

### 1.2.9 Neue Termine abfragen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `newAppointments` |
| data | `Appointment` |
* **JSON Anfrage:**
```json
{
   "action":"newAppointments",
   "request_id":123,
   "data":{
      "id":2
   }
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
   "data":[
      {
         "id":3,
         "start":"2022-01-01T12:00:00",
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
            "id":3,
            "created":"2022-03-09T12:29:14.692562",
            "status":"pending"
         }
      },
      {
         "id":4,
         "start":"2022-01-01T12:00:00",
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
            "id":4,
            "created":"2022-03-09T12:29:15.176562",
            "status":"pending"
         }
      }
   ],
   "action":"newAppointments",
   "response_status":200,
   "request_id":123
}
```
 

</details>

### 1.2.10 Alle FAQ-Fragen abfragen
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
 
</details>


### 1.2.11 Alle Spenderfragen abfragen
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

</details>

### 1.2.12 Statistik abfragen
<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| action | `getStatistic` |
| data | `Statistic` |
* **JSON Anfrage:**
```json
	{
	   "action":"getStatistic",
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
   "data":[
      {
         "id":1,
         "numberOfFirstTimeDonations":0,
         "totalBookedAppointments":4,
         "aged18to27":0,
         "aged28to37":0,
         "aged38to47":0,
         "aged48to57":0,
         "aged58to68":0,
         "acceptedRequests":0,
         "rejectedRequests":0,
         "cancelledRequests":1
      }
   ],
   "action":"getStatistic",
   "response_status":200,
   "request_id":123
}
```


</details>

---

### 1.2.12 Cronjob
<details>
<summary> Details </summary>

Termine, die länger als zwei Wochen zurückliegen, werden jeden Tag um 0.00 Uhr gelöscht. Hierzu wird das Package <a href=https://pypi.org/project/django-crontab/>django-crontab</a> genutzt. Die Funktion cron_job() in der Datei cron in der adminApi wird durch diese Package geplant und filtert und löscht alle Termine, die der Bedingung (Startdatum älter als vierzehn Tage) entsprechen. <b>Wichtig: Django-crontabs funktioniert nicht unter Windows.</b>

</details>