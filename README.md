🔐 Secure Login System using AWS Cognito 

📌 Project Overview 

This project demonstrates a secure, production-style authentication system built using AWS Cognito User Pools. 

It focuses on security best practices, least privilege, and free-tier AWS services, making it ideal for learning and portfolio showcase. 

The system supports: 

Secure user registration 

Email-based login 

Password validation 

Error handling for incorrect credentials 

Admin user management 

This project was tested with real users to validate authentication and warning mechanisms. 

 

🛡️ Key Security Features 

AWS Cognito User Pool–based authentication 

Strong password policy enforcement 

Email verification 

Secure error handling for invalid login attempts 

Admin group for privileged users 

MFA-ready design (Authenticator-based) 

No guest or anonymous access 

No direct AWS resource exposure 

Free-tier only implementation 

 

🏗️ Architecture Overview 

User (Browser) 
  | 
  v 
Login Page (Frontend) 
  | 
  v 
AWS Cognito User Pool 
  | 
  v 
JWT Tokens (ID / Access / Refresh) 
 

Identity pools, social logins (Google/SAML), and guest access were intentionally excluded to reduce attack surface and follow the principle of least privilege. 

 

🛠️ Technologies Used 

AWS Cognito (User Pools) 

AWS IAM 

AWS Console 

HTML / JavaScript 

JWT Authentication 

 

 

 

Create admin user using  IAM feature to avoid risks  

Then user iam user to work on these  type of project  

 

Create user pools  

 

These step are  important and essential in this project  

 

 

Now how our login page look and some test perform  

 

 

 

 

When user login with correct password and username this page direct them into end point or redirect on the given website and link  

 

When the password is incorrect  

 

When create a new  user on login page  

 

 

Get verification  

 

 

Show the website (end point ) 

🚀 How It Works 

User signs up using email and password 

Cognito verifies the email 

User logs in using valid credentials 

On success → authentication tokens are issued 

On failure → secure warning message is shown 

Admin users are managed using Cognito groups 

 

🧪 Testing & Validation 

Login tested with multiple users 

Incorrect password attempts trigger warnings 

Successful authentication verified end-to-end 

Admin and normal user separation validated 

 

🔐 Security Decisions 

Root AWS account never used for development 

Dedicated IAM admin user with MFA enabled 

Identity pools avoided to prevent unnecessary AWS access 

Guest access disabled 

Free-tier safe configuration only 

Password have some parameters  

 

📂 Project Structure 

secure-login-cognito/ 
│ 
├── frontend/ 
│   ├── index.html 
│   ├── login.js 
│   └── signup.js 
│ 
├── architecture/ 
│   └── architecture-diagram.png 
│ 
├── README.md 
└── LICENSE 
 

 

📈 Future Improvements 

API Gateway + Lambda integration 

Role-based access control (RBAC) 

CloudWatch logging and alerts 

AWS WAF integration 

Infrastructure as Code (Terraform / CloudFormation) 

 

👤 Author : Naveen jangid  

 

📄 License 

This project is licensed under the MIT License. 

This project demonstrates: 

Real-world cloud authentication 

Security-first architecture 

AWS Cognito hands-on experience 

Practical cloud security mindset 

 

 
