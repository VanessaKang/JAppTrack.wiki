Welcome to the JAppTrack wiki!

# Steps

1. Build models
2. Data validation
3. Unit tests
4. Create schemas in [Marshmallow](https://medium.com/analytics-vidhya/building-rest-apis-using-flask-restplus-sqlalchemy-marshmallow-cff76b202bfb)
5. Formalize API endpoints and documentation
* Application logic
* Logging
* Successful and error responses
* Error handling when data validation fails (examples are: no unique username)
6. Database backup solution (push to local S3 bucket (MinIO?) if creds are configured else local backup)
7. Dockerize application (containers for MinIO, API, RabbitQ/RedisQ/Celery, Web application, Database)
8. Background Task logic for downloading HTML page
* Save to database the status of the task
* Error Logic
* Notifications
* Web scraping
* Task RabbitQ/Celery/RedisQ/etc
9. Deploy to Heroku
* SSL self-signed cert
* Separate database container
* error handling emails sent to personal email (admin)
10. CI/CD
* unit testing
* build dockerfile/docker-compose
* deploy containers to heroku
11. Deployment documentation instructions for heroku or local deployment (docker containers) for any users including database backups
12. Considerations for prod
* Deploying secrets
* Security of heroku app
* Security of application (LFI, etc)
* Email creds (How to save them)
13. Build web application 
14. Flask seeding command for bulk data upload
15. Helper script for uploading to the API outside of project root