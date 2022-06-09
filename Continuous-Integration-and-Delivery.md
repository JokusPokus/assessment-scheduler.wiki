I have implemented a CI/CD pipeline to ensure that modifications are seamlessly tested and shipped to production. The pipeline is based on GitHub actions that implement VCS-triggered automation workflows, such as running tests, building docker images, and deploying containers to production. The pipeline is described in detail in the diagram below. 

Ways to improve the pipeline would be additional logging and notifications, for example through webhooks with Slack or Discord. Since this has been a one-person effort so far, I did not consider this worthwhile.

![pipeline_diagram](https://user-images.githubusercontent.com/55152414/172677163-211f22d2-b4bc-48e6-8e11-133e11dec353.jpg)