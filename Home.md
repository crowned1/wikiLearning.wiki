# YAPI API Documentation 

## Appointments - Search
### getAppointments(_token,_guid,_date,_callback,_log)
Retrieves appointment information for a specified date
<details>
  <summary>
    More
  </summary>
  <pre><u>Request Parameters:</u>
  <b>(_token,_guid,_date,_callback,_log)</b>
       _token    - security token (is not used yet)
       _guid     - practice GUID
       _date     - appointment date in MM/DD/YYYY
       _callback - the name of the function that gets array of appointment objects. Must be in global scope. 
       _log      - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   **** NEED TO FILL THIS ****
  </pre>
</details>

### getAppointmentsEx(_token,_guid,_date,_callback,_callback2,_log)
Use to update load status for appointment retrieval
<details>
  <summary>
    More
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
      _token     - security token (is not used yet)
      _guid      - practice GUID
      _date      - appointment date in MM/DD/YYYY
      _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
      _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
      _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   ***** NEED TO FILL THIS ******
  </pre>
</details>

## ASAP
### getASAPList(_token,_guid,_callback,_log)
Retrieves the ASAP List
<details>
  <summary>
    More
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_callback,_log)</b>
      _token    - security token (is not used yet)
      _guid     - practice GUID
      _callback - the name of the function that gets array of appointment objects. Must be in global scope. 
      _log      - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   {  
      "total": number,
      "current": number,
      "classname": string,
      "appointment_date": ISO date string,
      "appointment_time": number,
      "appointment_length": number,
      "appointment_reason": string,
      "appointment_note": string,
      "appointment_providers": array(containing strings),
      "appointment_id": string,
      "patient_id": string,
      "patient_first": string,
      "patient_last": string,
      "patient_preferred": string,
      "patient_phone": tring,
      "patient_mobile": string,
      "patient_gender": string,
      "patient_birthdate": ISO date string,
      "patient_age": number
}
  </pre>
</details>

## Care Call
### getCCList(_token,_guid,_date,_callback,_log) 
Retrieves the Care Call List
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
     ** Not clear what this returns ***
  </pre>
</details>

### getPatientsByIds(_token,_guid,_idlist,_callback,_log)
This endpoint retrieves patient information by patient ID retrieval. Commonly used to update load status while finding a patient.
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_idlist,_callback,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _idlist    - comma separated list of patient ids 
                       NOTE: make sure there are no spaces around commas (ie: '1,1010,20')
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   [
     {
       "classname": "patient",
       "total": 1,
       "current": 0,
       "f": "Steve",
       "l": "Mathis",
       "x": "",
       "p": "",
       "i": "1010",
       "r": "1010",
       "d": {
         "classname": "address",
         "a": "22421 Touchstone Ct",
         "b": "",
         "c": "Santa Clarita",
         "s": "CA",
         "z": "91390",
         "y": ""
       },
       "b": "1965-04-01T08:00:00Z",
       "s": "O",
       "g": "M",
       "h": "6613674094",
       "m": "8183597302",
       "w": "3108594422",
       "e": "smathis@gavindebecker.com",
       "q": "C2562602",
       "n": "545472340",
       "y": 0,
       "u": "",
       "t": [],
       "z": [
         "Allergies",
         "Sinus Problems",
         "Nervous"
       ],
       "re": [],
       "lv": "2008-11-06T08:00:00Z",
       "fv": "2008-02-28T08:00:00Z",
       "fp": "Married",
       "hh": {
         "m": [
           {
             "d": "Allergies",
             "i": "",
             "n": ""
           },
           {
             "d": "Sinus Problems",
             "i": "",
             "n": ""
           },
           {
             "d": "Nervous",
             "i": "",
             "n": ""
           }
         ],
         "a": [],
         "e": [],
         "c": [],
         "hm": true,
         "ha": false,
         "he": false,
         "hp": false,
         "hd": false,
         "hy": false
       },
       "properties": [
         {
           "key": "SSN",
           "value": "545472340"
         },
         {
           "key": "DL",
           "value": "C2562602"
         },
         {
           "key": "WORKPHONE",
           "value": "3108594422"
         },
         {
           "key": "PREFNAME",
           "value": ""
         },
         {
           "key": "MIDDLE",
           "value": ""
         },
         {
           "key": "SALUTATION",
           "value": ""
         },
         {
           "key": "LASTVISIT",
           "value": "633615264000000000"
         },
         {
           "key": "FIRSTVISIT",
           "value": "633397536000000000"
         },
         {
           "key": "CONSENTDATE",
           "value": "633724128000000000"
         },
         {
           "key": "PATSTATUS",
           "value": "O"
         },
         {
           "key": "EMPLOYER",
           "value": "Gavin Debecker and Associates\t11684 Ventura Blvd. #440\t\tStudio City\tCA\t91604\tUSA"
         },
         {
           "key": "FAMILYPOSITION",
           "value": "Married"
         },
         {
           "key": "BALANCE",
           "value": "-33.70"
         },
         {
           "key": "_BALANCE",
           "value": "-33.70"
         },
         {
           "key": "_INSCLAIM",
           "value": "0"
         },
         {
           "key": "FAMILYID",
           "value": "1010"
         },
         {
           "key": "ADDRESSID",
           "value": "1634"
         },
         {
           "key": "ISFAMILYADDRESS",
           "value": "1"
         },
         {
           "key": "CLAIMINFOID",
           "value": "0"
         },
         {
           "key": "PATGUID",
           "value": "1010"
         },
         {
           "key": "DBVERSION",
           "value": "36"
         },
         {
           "key": "MISSDAPPOINTMENT",
           "value": "1"
         },
         {
           "key": "LASTMISSEDAPPOINTMENT",
           "value": "633451968000000000"
         },
         {
           "key": "STUDENTSTATUS",
           "value": "Non student"
         },
         {
           "key": "SCHOOLNAME",
           "value": ""
         },
         {
           "key": "ProvID1",
           "value": ""
         },
         {
           "key": "ProvID2",
           "value": ""
         },
         {
           "key": "EMPLOYERID",
           "value": "4292"
         },
         {
           "key": "PRIMBENEFIT",
           "value": "0"
         },
         {
           "key": "SECBENEFIT",
           "value": "0"
         },
         {
           "key": "PRIMINSID",
           "value": "9718"
         },
         {
           "key": "SECINSID",
           "value": "0"
         }
       ]
     }
   ]
</pre>
</details>

## General 
### getPreferences
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getProviders
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### Is Housekeeping
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### isAlive
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### poke
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### presence
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### setPreferences
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### Test Large buffer
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getCapabilities
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Offline
### getAppointmentCache
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Patient - Appointments
### getFamilyAppointments
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getFamilyAppointmentsEx
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getPatientAppointments
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Patient - Email
### getEmailById
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getEmailHistory
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getEmailTextById
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Patient- Search
### findPatientByEmail
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientByEmailEx
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientByName
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientByNameEx
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientByPhoneEx
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientByPhoneFast
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Patient - Summary
### getFamily
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getFamilyEx
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## Patient - Text
### getTextHistory
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

## Text Messages	
### findPatientByPhone
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### findPatientNamesByPhoneFast
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getTwilioHello
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### queryText
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### queryTextByPhone
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### sendText
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### sendTextFromOffice
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>


## User Management
### createUser()
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### disableUser()
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>

### getUsers
<details>
<summary>
    Details
  </summary>
  <pre><u>Request Parameters:</u>
    <b>(_token,_guid,_date,_callback,_callback2,_log)</b>
          _token     - security token (is not used yet)
          _guid      - practice GUID
          _date      - appointment date in MM/DD/YYYY
          _callback  - the name of the function that gets array of appointment objects. Must be in global scope. 
          _callback2 - is a function in window scope that takes two parameters: 1) total number of appointments expected; 2) current number of appointments received
          _log       - pass 1 if detailed logging is required; otherwise 0
   </pre>
   <pre>
   <u>Response:</u>
   
  </pre>
</details>
