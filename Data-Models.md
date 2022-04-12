# Data models
## API / Backend
### User
* **id** -> *id*
* **name** -> *string*
* **role** -> *enum [admin, guest]*
* **password** -> *string*

### Patient
* **id** -> *id*
* **name** -> *string*
* **telephone_number** -> *string*
* **email** -> *string*
* **status** -> *enum [active, inactive]*
* **debt** -> *integer*

### Payment
* **id** -> *id*
* **amount** -> *integer*
* **date** -> *date*
* **type** -> *enum [cash, transfer, card]*
* **patient_id** -> *id*

### Appointment
* **id** -> *id*
* **date** -> *datetime*
* **patient_id** -> *id*
* **status** -> *enum[scheduled, completed, cancelled]*

### Consult
* **id** -> *id*
* **patient_id** -> *id*
* **notes** -> *text*
* **appointment_id** -> *id*
* **cost** -> *integer*