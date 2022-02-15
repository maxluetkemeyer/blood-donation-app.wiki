Weitere Informationen zum Backend<br>
Updates/Issues mit docker etc.

# 1. Endpunkte

Dokumentation Endpunkte

## 1.1 User-API

### 1.1.1 Freie Termine anzeigen

* **URL**

  /appointments?date=YYYY-MM-DD

* **Methoden:**
  

  `GET`
  
*  **URL Parameter**


   **Required:**
 
   `date=[DateField]`

* **Sample Success Response:**
  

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

 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 


### 1.1.2 Termin buchen

* **URL**

  /appointment

* **Methoden:**
  

  `POST`
  
*  **URL Parameter**
None

* **Sample Call:**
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

* **Sample Success Response:**
  

  * **Code:** 200 <br />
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

 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** 
```json
{
    "error": "HTTP_400_BAD_REQUEST",
    "message": "du bist ein schlingel"
}
```

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

### 1.1.3 Terminstatus anzeigen

* **URL**

  /appointment_status

* **Methoden:**
  

  `GET`
  
*  **URL Parameter**

  **Required:**
 
   `id=[Integer]`


* **Sample Success Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[
    {
        "id": 1,
        "request": {
            "id": 1,
            "created": "2022-02-15T11:57:13.094841Z",
            "status": "requested"
        }
    }
]
```

 
* **Error Response:**


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 


### 1.1.4 FAQ-Fragen anzeigen

* **URL**

  /faqquestions

* **Methoden:**
  

  `GET`
  
*  **URL Parameter**

None

* **Sample Success Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[{ "TODO": "TODO"}]             
```



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

### 1.1.5 Spenderfragen anzeigen

* **URL**

  /donationquestions

* **Methoden:**
  

  `GET`
  
*  **URL Parameter**

None

* **Sample Success Response:**
  

  * **Code:** 200 <br />
    **Content:** 
```json
[{ "TODO": "TODO"}]             
```



* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 
