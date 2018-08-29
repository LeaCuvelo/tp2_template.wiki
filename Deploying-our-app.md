This document, provides to you the steps to deploy our app in local way.

Is required install Git & Docker to proceed.

[GIT Install](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[Docker Installer](https://tuleap-documentation.readthedocs.io/en/latest/developer-guide/quick-start/install-docker.html)

1. Clone the repo with the command or download the project
    * Clone: ```git clone https://github.com/LeaCuvelo/tp2_template.git```
2. Initialize Docker in your pc.

![Docker running on macOS](https://imgur.com/3PrUKO3)

3. Open a terminal in the root directory
    * Build and run the containers
        * ```docker-compose up -d```
        * That's all to start the database server, phpmyadmin and the python server. You can check it through the command ```docker ps``` and you could see the containers up. Also, you can enter in http://localhost:8080 and you have to see the welcome page of phpmyadmin.
    * Check the project in http://localhost:8888


![Starting Docker](https://github.com/LeaCuvelo/tp2_template/blob/master/Pictures_Wiki/docker1.png)

![Running docker in background](https://imgur.com/BOXVP9d)

NOTE: If you want to close up the docker, run the following command: `docker-compose kill`

Result:

![Closing Docker](https://imgur.com/CeEYpuf)

4. Thats it, we had our app run localy, just open a browser and redirect to http://localhost:8888/

![Running Meteorology Station](https://imgur.com/52jCUBk)
