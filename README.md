# CST8915 Lab 1: Algonquin Pet Store on Azure VM

**Student Name**: Faiza Boudehane
**Student ID**: 041273470
**Course**: CST8915 Full-stack Cloud-native Development
**Semester**: Winter 2026

---

## Demo Video

🎥 [Watch Demo Video](https://www.youtube.com/watch?v=LkNKt0nwm5E)

---

## Technical Explanations

### Order Service (Node.js)

Purpose: This service is connected to the RabbitMQ where orders are sent to once the user confirm order.
Technology Stack: Node.js
Architecture Role: This service has a separate code from other parts of the application architecture, which make it a microservice.
Inter-Service Communication: Ths front page send orders to it by a POST , while this service is connected to the RabbitMQ for orders backup.

### Product Service (Rust)

Purpose: This service will provide us the list of available products.
Technology Stack: Rust
Architecture Role: This service has a separate code from other parts of the application architecture, which make it a microservice.
Inter-Service Communication: endpoint interact with the front by the GET method request received from the frontend.

### Store Front (Vue.js)

Purpose: this service is the frontend on the application where users can orders products.
Technology Stack: Vue.js
Architecture Role: This service has a separate code from other parts of the application architecture, which make it a microservice.
Inter-Service Communication: This service get the product list from the the Products microservice and when the button for confirming order is cliked the order is posted to Orders microservice.

---
## Challenges and Learnings (Optional)
As a non developer, the lab challenged me to try to understand from the front and backend terms to the code! 
