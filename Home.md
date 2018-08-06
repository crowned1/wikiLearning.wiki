# YAPI API Documentation 

## TOC

### User Management
* createUser
<details>
  <summary>
    More Details
  </summary>
  <pre>Method:
    Post
   Request:
  https://{{HOST}}/xxx/api/server/bla/bla/bla
  Body Param { "hostOrIp": "XXX.XX.XXX", "username": "admin" }
  Response:
  { "Status": "success", "statusCode": "10000", "statusMessage": "Operation Performed Successfully", "responseData": "... }</pre>
</details>
<hr>
* disableUser
<details>
  <summary>
    More Details
  </summary>
  <pre>Method:
    Post
   Request:
  https://{{HOST}}/xxx/api/server/bla/bla/bla
  Body Param { "hostOrIp": "XXX.XX.XXX", "username": "admin" }
  Response:
  { "Status": "success", "statusCode": "10000", "statusMessage": "Operation Performed Successfully", "responseData": "... }</pre>
</details>
<hr>

### Patient- Search
* findPatientByEmail
* findPatientByEmailEx
* findPatientByName
* findPatientByNameEx
* findPatientByPhoneEx
* findPatientByPhoneFast

### Text Messages	
* findPatientByPhone
* findPatientNamesByPhoneFast
* getTwilioHello
* queryText
* queryTextByPhone
* sendText
* sendTextFromOffice

### Offline
* getAppointmentCache

### Appointments- Search
* getAppointments
* getAppointmentsEx

### ASAP
* getASAPList

### General
* getCapabilities

### Care Call
* getCCList

### Patient - Email
* getEmailById
* getEmailHistory
* getEmailTextById

### Patient - Summary
* getFamily
* getFamilyEx

### Patient - Appointments
* getFamilyAppointments
* getFamilyAppointmentsEx
* getPatientAppointments

### Patient - Text
* getTextHistory

### Care Call 
* getPatientsByIds

### General 
* getPreferences
* getProviders
* Is Housekeeping
* isAlive
* poke
* presence
* setPreferences
* Test Large buffer

### User Management
* getUsers