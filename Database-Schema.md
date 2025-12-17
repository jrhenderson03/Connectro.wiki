## Purpose

Documenting the Firestore database structure being used in Connectro. Details the variables and usages that manage everything in the app, from user data and document uploading / translating

## Collections and Documents

### Users

Fields:
- ```email```: String
- ```display_name```: String
- ```photo_url```: Image Path
- ```uid```: String
- ```created_time```: DateTime
- ```phone_number```: String
- ```birthday```: DateTime
- ```location```: String

### Company Info

Fields:
- ```company_name```: String
- ```company_email```: String
- ```company_phone```: String
- ```company_address```: String

### Invoice

Fields:
- ```company_name```: String
- ```company_email```: String
- ```company_phone```: String
- ```company_address```: String
- ```client_name```: String
- ```client_email```: String
- ```client_phone```: String
- ```client_address```: String
- ```invoice_number```: Integer
- ```date```: DateTime
- ```due_date```: DateTime
- ```descriptions```: List <String>
- ```unit_price```: List <Double>
- ```unit_quantity```: List <Double>
- ```payment_instructions```: String

### Estimate

Fields:
- ```company_name```: String
- ```company_email```: String
- ```company_phone```: String
- ```company_address```: String
- ```client_name```: String
- ```client_email```: String
- ```client_phone```: String
- ```client_address```: String
- ```invoice_number```: Integer
- ```date```: DateTime
- ```due_date```: DateTime
- ```descriptions```: List <String>
- ```unit_price```: List <Double>
- ```unit_quantity```: List <Double>
- ```payment_instructions```: String

### User Generated Document

Fields:
- ```document_name```: String

## Relationships

### User Generated Document to invoice and estimate

- One-to-Many
- passes along document name to the type of document being translated

### User to Company Info
- One-to-One

## JSON Schema
``` {
  "tasks": ,
  "companyInfo": ,
  "clientInfo": ,
  "documentType": "Invoice"
}```