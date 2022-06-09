Cyber Security concerns have been part of the entire development process. 

Since the assessment scheduler is not publicly accessible, it is highly unlikely that an untrusted user gains access. This is reinforced by strict password requirements, such as a minimal length of 15 characters. 

An important security topic is the handling of project secrets. Here, most secrets (such as the superuser password) are stored on a Google key management service, and access is properly logged. Google credentials for database migration and deployment during CI/CD are stored as GitHub repo secrets that not even the repo owner can access. Access to keys and cloud components is bound to GCP service accounts with specific roles and associated permissions, following the principle of least privilege.

As an example of a clear distinction between service account privileges, consider the creation of a Django admin user. Such a "super user" is necessary to access the scheduling service in the first place. Here, the secret manager service creates a password and saves it as a project secret. While the CloudBuild service account has access to the password and can therefore create the admin user via a database migration, the CloudRun service account does not have this permission. To log into the admin, one needs to manually access the password on GCP. 

For user authentication, JavaScript Web Tokens (JWT) are in place. The access and refresh token lifetimes are set to 1 hour and 7 days, respectively. Any request to the API needs to provide a valid access token - otherwise, it is rejected with an authentication error.

Sensitive data, namely information about assessments to be scheduled, are stored in the database and the cloud storage bucket. Both components are subject to strict access limitations. The database cannot be accessed from outside the cloud boundary and is exposed only to the CloudRun and CloudBuild service accounts.

Further cyber security measures that could be implemented include logging of login attempts and anomaly detection, as well as the creation of security plans and onboarding guides for potential new developers.