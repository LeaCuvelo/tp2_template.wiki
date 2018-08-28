This document, provides to you the steps to deploy our app in local way.

Is required install Git & Docker to proceed.

[GIT Install](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[Docker Installer](https://tuleap-documentation.readthedocs.io/en/latest/developer-guide/quick-start/install-docker.html)

## Installation
1. Clone the repo with the command or download the project
    * Clone: ```git clone https://github.com/LeaCuvelo/tp2_template.git```
2. Initialize Docker in your pc.

![Docker running on macOS](https://imgur.com/3PrUKO3)

2. Config the .env file
    * Warning: if you change these vars, you must change it in the database.py file
3. Open a terminal in the root directory
    * Build and run the containers
        * ```docker-compose up -d```
        * That's all to start the database server, phpmyadmin and the python server. You can check it through the command ```docker ps``` and you could see the containers up. Also, you can enter in http://localhost:8080 and you have to see the welcome page of phpmyadmin.
    * Check the project in http://localhost:8888

