
```
[Unit]
Description=Java Spring Boot Application
After=network.target
[Service]
User=dhee
WorkingDirectory=/home/dhee/hng_boilerplate_java_web
ExecStart=/home/dhee/hng_boilerplate_java_web/mvnw spring-boot:run
StandardOutput=file:/home/dhee/hng_boilerplate_java_web/app.log
StandardError=file:/home/dhee/hng_boilerplate_java_web/app.log
#Restart=on-failure
[Install]
WantedBy=multi-user.target
```