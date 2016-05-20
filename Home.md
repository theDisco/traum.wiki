# Documentation

## TFW Client-API
The Client-API is a REST compliant interface created and owned by traum-ferienwohnungen.

[https://clientapi.traum-ferienwohnungen.de/apigility/documentation](https://clientapi.traum-ferienwohnungen.de/apigility/documentation)

## theDisco/traum PHP Client
Traum is a PHP Client for TFW Client-API.

## Roadmap

### Occupancy

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/occupancy | :no_entry_sign: 
POST /listing/:listing_id/occupancy| :no_entry_sign: 
PATCH /listing/:listing_id/occupancy | :no_entry_sign: 
GET /listing/:listing_id/occupancy[/:occupancy_id] | :no_entry_sign: 
PATCH /listing/:listing_id/occupancy[/:occupancy_id] | :no_entry_sign: 
PUT /listing/:listing_id/occupancy[/:occupancy_id] | :no_entry_sign: 

### PriceTable

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/price-table | :white_check_mark: 
POST /listing/:listing_id/price-table | :white_check_mark: 
DELETE /listing/:listing_id/price-table | :white_check_mark: 
PATCH /listing/:listing_id/price-table | :white_check_mark: 
GET /listing/:listing_id/price-table[/:price_table_id] | :no_entry_sign: 
PATCH /listing/:listing_id/price-table[/:price_table_id] | :no_entry_sign: 
PUT /listing/:listing_id/price-table[/:price_table_id] | :no_entry_sign: 

### PaymentOption

Endpoint | Implemented
-------- | -----------
GET /payment-option[/:listing_id] | :white_check_mark: 
PATCH /payment-option[/:listing_id] | :white_check_mark: 

### Picture

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/picture | :white_check_mark: 
POST /listing/:listing_id/picture | :white_check_mark: 
DELETE /listing/:listing_id/picture | :white_check_mark: 
GET /listing/:listing_id/picture[/:picture_id] | :no_entry_sign: 
PATCH /listing/:listing_id/picture[/:picture_id] | :no_entry_sign: 
DELETE /listing/:listing_id/picture[/:picture_id] | :no_entry_sign: 

### PictureTitle

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/picture/:picture_id/picture-title | :white_check_mark: 
GET /listing/:listing_id/picture/:picture_id/picture-title[/:picture_title_id] | :white_check_mark: 
PATCH /listing/:listing_id/picture/:picture_id/picture-title[/:picture_title_id] | :white_check_mark: 

### AdditionalCharge

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/additional-charge | :white_check_mark: 
POST /listing/:listing_id/additional-charge | :white_check_mark: 
DELETE /listing/:listing_id/additional-charge | :white_check_mark: 
GET /listing/:listing_id/additional-charge[/:additional_charge_id] | :no_entry_sign: 
PATCH /listing/:listing_id/additional-charge[/:additional_charge_id] | :no_entry_sign: 
DELETE /listing/:listing_id/additional-charge[/:additional_charge_id] | :no_entry_sign: 

### Arrival

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/arrival | :white_check_mark: 
POST /listing/:listing_id/arrival | :white_check_mark: 
DELETE /listing/:listing_id/arrival | :white_check_mark: 
GET /listing/:listing_id/arrival[/:arrival_id] | :white_check_mark: 
DELETE /listing/:listing_id/arrival[/:arrival_id] | :white_check_mark: 

### Room

Endpoint | Implemented
-------- | -----------
GET /listing/:listing_id/room | :white_check_mark: 
POST /listing/:listing_id/room | :white_check_mark: 
DELETE /listing/:listing_id/room | :white_check_mark: 
GET /listing/:listing_id/room[/:room_id] | :white_check_mark: 
PATCH /listing/:listing_id/room[/:room_id] | :white_check_mark: 
DELETE /listing/:listing_id/room[/:room_id] | :white_check_mark: 