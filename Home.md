### Api - Customer (**mos-customer-api**)
 
&nbsp;  
  
![Customer Api](https://github.com/user-attachments/assets/6f8ed0b8-adcc-4b7e-ab97-7613dafe7695) 

&nbsp;

The Customer Api provides functionality for customer data.

The endpoints available are:

* Get - **/customer/logged-in**, gets the customer details of the logged in user.  
* Put - **/customer/update**, updates the customer details.  

Security is via jwt token.

The Customer Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Customer Microservice Database Design

<img src="https://github.com/user-attachments/assets/9a87d367-2c08-4cb2-b9a7-3ed159f05690" width="20%"/>  

### Code

The code for **mos-customer-api** can be found at [code](https://github.com/HammerheadShark666/mos-customer-api)
