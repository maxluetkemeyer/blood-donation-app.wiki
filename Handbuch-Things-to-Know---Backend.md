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

* **Erfolgreiche Anfrage:**
  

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


* **Beispielanfrage:**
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

* **Erfolgreiche Anfrage:**
  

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
| URL | /appointment_status |
| Methoden | `GET` |
| URL Parameter | Benötigt: `id=[Integer]` |

* **Erfolgreiche Anfrage:**
  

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

 
* **Fehlermeldung:**


* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 

</details>

### 1.1.4 FAQ-Fragen anzeigen

<details>
<summary> Details </summary>

| | |
| ----------- | ----------- |
| URL | /faqquestions |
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

### 1.1.5 Spenderfragen anzeigen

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

