# **Features & API Endpoints**

***

## **User Management**

* 🔵 `POST` `/api/users/create` – Create a new user  
* 🟠 `PUT` `/api/users/{id}` – Update user by ID  
* 🔴 `DELETE` `/api/users/{id}` – Delete user by ID  
* 🟢 `GET` `/api/users/all` – Retrieve all users  
* 🟢 `GET` `/api/users/by-id/{id}` – Get user by ID  
* 🟢 `GET` `/api/users/by-name/{name}` – Get user by name  
* 🟢 `GET` `/api/users/by-type/{type}` – Get users by type  

***

## **Volunteer Management**

* 🔵 `POST` `/api/volunteers` – Create a volunteer  
* 🟠 `PUT` `/api/volunteers/{id}/status` – Update volunteer status  
* 🟠 `PUT` `/api/volunteers/{id}/skills` – Update volunteer skills  
* 🟠 `PUT` `/api/volunteers/{id}/availability` – Update volunteer availability  
* 🟢 `GET` `/api/volunteers/status/{status}` – Filter volunteers by status  
* 🟢 `GET` `/api/volunteers/availability/{availability}` – Filter volunteers by availability  
* 🟢 `GET` `/api/volunteers/search?keyword=...` – Search volunteers by skill keyword  

***

## **Organization-Volunteer Link**

* 🔵 `POST` `/api/orgVolunteer/add` – Add organization-volunteer link  
* 🟠 `PUT` `/api/orgVolunteer/{id}/status` – Update organization-volunteer status  
* 🟠 `PUT` `/api/orgVolunteer/updateSkills/{id}` – Update skills  
* 🟢 `GET` `/api/orgVolunteer/{id}` – Get by ID  
* 🟢 `GET` `/api/orgVolunteer/organization/{orgId}` – Get volunteers by organization  
* 🟢 `GET` `/api/orgVolunteer/volunteer/{volunteerId}` – Get organizations by volunteer  
* 🟢 `GET` `/api/orgVolunteer/all` – Get all organization-volunteer entries  

***

## **Orphanage Management**

* 🟠 `PUT` `/api/orphanages/{id}` – Update orphanage  
* 🟠 `PUT` `/api/orphanages/{id}/capacity` – Update capacity  
* 🟠 `PUT` `/api/orphanages/{id}/orphan-count` – Update orphan count  
* 🟢 `GET` `/api/orphanages/verified/{status}` – Filter by verification status  
* 🟢 `GET` `/api/orphanages/capacity-greater-than/{value}` – Filter by capacity  

***

## **Orphan Management**

* 🔵 `POST` `/api/orphan/create` – Add an orphan  
* 🟠 `PUT` `/api/orphan/{id}` – Update orphan  
* 🔴 `DELETE` `/api/orphan/{id}` – Delete orphan  
* 🟢 `GET` `/api/orphan/by-id/{id}` – Get orphan by ID  
* 🟢 `GET` `/api/orphan/by-name/{name}` – Get orphan by name  
* 🟢 `GET` `/api/orphan/all` – Get all orphans  

***

## **Help Requests**

* 🔵 `POST` `/api/help-requests` – Add help request  
* 🟠 `PUT` `/api/help-requests/{id}/title` – Update help request title  
* 🟠 `PUT` `/api/help-requests/{id}/description` – Update help request description  
* 🟠 `PUT` `/api/help-requests/{id}/status` – Update help request status  
* 🔴 `DELETE` `/api/help-requests/{id}` – Delete help request  
* 🟢 `GET` `/api/help-requests` – Get all help requests  
* 🟢 `GET` `/api/help-requests/{id}` – Get help request by ID  
* 🟢 `GET` `/api/help-requests/status/{status}` – Filter by status  
* 🟢 `GET` `/api/help-requests/title/{title}` – Search by title  
* 🟢 `GET` `/api/help-requests/orphanage/{orphanageId}` – Get by orphanage ID  

***

## **Donations**

* 🔵 `POST` `/api/donations/donate?donorId=...` – Make a donation  
* 🟢 `GET` `/api/donations/{donorId}` – Get donations by donor  
* 🟢 `GET` `/api/donations/totalAmount/{donorId}` – Get total donated amount  
* 🟢 `GET` `/api/donations/total/{donorId}` – Get total donations  
* 🟢 `GET` `/api/donations/payment-intent/{paymentIntentId}` – Get payment status  
* 🟢 `GET` `/api/donations/filter` – Filter donations by type and amount  
* 🔵 `POST` `/api/donations/webhook` – Stripe webhook  
* 🟠 `PUT` `/api/donations/{donationId}?donorId=...` – Update donation  
* 🔴 `DELETE` `/api/donations/{donationId}` – Delete donation  

***

## **Logistics Requests**

* 🔵 `POST` `/api/logistics-requests/create` – Create logistics request  
* 🟠 `PUT` `/api/logistics-requests/{id}` – Update logistics request  
* 🔴 `DELETE` `/api/logistics-requests/{id}` – Delete logistics request  
* 🟢 `GET` `/api/logistics-requests` – Get all logistics requests  
* 🟢 `GET` `/api/logistics-requests/donor/{donorId}` – Get by donor ID  
* 🟢 `GET` `/api/logistics-requests/donor/{donorId}/latest` – Get latest 5 by donor  
* 🟢 `GET` `/api/logistics-requests/orphanages/request-count` – Request count per orphanage  

***

## **Shipment Tracking**

* 🔵 `POST` `/api/shipment-tracking/create` – Create shipment tracking entry  
* 🟠 `PUT` `/api/shipment-tracking/update/{shipmentId}` – Update shipment  
* 🟢 `GET` `/api/shipment-tracking/is-delivered/{shipmentId}` – Is delivered?  
* 🟢 `GET` `/api/shipment-tracking/check-status/{shipmentId}` – Check status  
* 🟢 `GET` `/api/shipment-tracking/by-status?status=...` – Filter by status  
* 🟢 `GET` `/api/shipment-tracking/statistics` – Shipment statistics  
* 🟢 `GET` `/api/shipment-tracking/by-update-time-range?startDate=...&endDate=...` – Filter by time  
* 🟢 `GET` `/api/shipment-tracking/by-logistics-request/{logisticsRequestId}` – Get by logistics request  
* 🔴 `DELETE` `/api/shipment-tracking/delete/{shipmentId}` – Delete shipment  

***

## **Notifications**

* 🔵 `POST` `/api/email/send` – Send email notification  

***

## **News**

* 🔵 `POST` `/api/news` – Add news article  
* 🟠 `PUT` `/api/news/{id}` – Update news  
* 🔴 `DELETE` `/api/news/{id}` – Delete news  
* 🟢 `GET` `/api/news` – Get all articles  
* 🟢 `GET` `/api/news/{id}` – Get article by ID  

***

## **Partnerships**

* 🔵 `POST` `/api/Partnership/create` – Create partnership  
* 🟠 `PUT` `/api/Partnership/{id}` – Update partnership  
* 🔴 `DELETE` `/api/Partnership/{id}` – Delete partnership  
* 🟢 `GET` `/api/Partnership/type/{type}` – Filter by type  
* 🟢 `GET` `/api/Partnership/sorted/agreement-date` – Sorted by agreement date  
* 🟢 `GET` `/api/Partnership/organization/{organizationId}` – Get by organization ID  
* 🟢 `GET` `/api/Partnership/organization/{orgId}/status/{status}` – Filter by org and status  

***

## **Reviews**

* 🔵 `POST` `/api/Review/create` – Create review  
* 🟠 `PUT` `/api/Review/{reviewId}` – Update review  
* 🔴 `DELETE` `/api/Review/{reviewId}` – Delete review  
* 🟢 `GET` `/api/Review/by-target?targetId=...&targetType=...` – Filter by target  
* 🟢 `GET` `/api/Review/by-rating?rating=...` – Filter by rating  

***

## **Relief Campaigns**

* 🔵 `POST` `/api/relief-campaigns` – Create campaign  
* 🟠 `PUT` `/api/relief-campaigns/{id}` – Update campaign  
* 🔴 `DELETE` `/api/relief-campaigns/{id}` – Delete campaign  
* 🟢 `GET` `/api/relief-campaigns` – Get all campaigns  
* 🟢 `GET` `/api/relief-campaigns/{id}` – Get by ID  
* 🟢 `GET` `/api/relief-campaigns/search?keyword=...` – Search campaigns  
* 🟢 `GET` `/api/relief-campaigns/organization/{orgId}` – Get by organization  
* 🟢 `GET` `/api/relief-campaigns/active` – Get active campaigns  

***

## **Transaction Fees**

* 🔵 `POST` `/api/transaction-fees` – Create fee  
* 🟢 `GET` `/api/transaction-fees` – Get all fees  
* 🟢 `GET` `/api/transaction-fees/{id}` – Get fee by ID  
* 🔴 `DELETE` `/api/transaction-fees/{id}` – Delete fee  
* 🟢 `GET` `/api/transaction-fees/type/{type}` – Filter by donation type  
* 🟢 `GET` `/api/transaction-fees/percentage/{percentage}` – Filter by percentage  
* 🟢 `GET` `/api/transaction-fees/donation/{donationId}` – Get by donation ID  
* 🟢 `GET` `/api/transaction-fees/total-fees/donor/{donorId}` – Total fees by donor  
* 🟢 `GET` `/api/transaction-fees/after-date?date=...` – Fees after specific date  

***

## **Reports**

* 🟢 `GET` `/api/reports/orphans/health-summary` – Orphan health summary  
* 🟢 `GET` `/api/reports/donations` – Donation reports 

 
***
Access our Swagger-generated API documentation here:

[Swagger Docs](https://682e40392ee7d0f07dfebe11--visionary-cendol-fa6b86.netlify.app)

This interactive Swagger UI provides detailed information about all available endpoints, request parameters, and response formats.
