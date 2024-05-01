## AWS
- [[2023, FULL] AWS EC2 & ELB(ALB) & WAF 설치부터 테스트, 제거까지](https://youtu.be/aQroxnGXyTs)
- [EC2 생성하기](https://velog.io/@hanif/AWS-EC2-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0) 

## netlify
- https://www.netlify.com/

## Google Cloud Platform(GCP)
- https://cloud.google.com/
### create vm instance in GCP
```
@ new project with ['test_myproject']
@ Compute Engine > VM instance with ['team-spring-mysql-fastapi-mongo'] (basic) > Disk size : 50G, Choose all with Firewall
```
### setup in GCP
```
@ connect SSH with 'team-spring-mysql-fastapi-mongo'
~$ sudo apt install -y unzip docker-compose nginx 

~$ lscpu
~$ df -h
~$ sudo docker system prune

@ https://cocolabhub.com/teams/list > click button 'shell' to want it on list
~$ wget -O docker_files.zip http://cocolabhub.com/comodules/r/download/6625d9c534fee91cdca43c0
~$ unzip docker_files.zip -d docker_folder && cd ./docker_folder
~/docker_folder$ sudo docker-compose build --no-cache
~/docker_folder$ sudo docker-compose --project-name teams_java_jupyterlab_mysql up -d

~$ sudo docker ps
~$ sudo docker exec -it [teams_java_jupyterlab_mysql_springboot_3.1.1_fastapi_1] bash
```
### kill and start fastapi server in docker
```
~# ps aux | grep uvicorn 
~# kill <PID>
~# apt-get update && apt install -y nano
~# cd /apps/fastapis/app && nano .env
/apps/fastapis# cd ../ && git pull
/apps/fastapis# nohup uvicorn app.main:app --reload --host 0.0.0.0 --port 8000 --workers 2 & 
outside_docker:~$ wget http://localhost:8000
```
### kill and start springboots server in docker
```
~# ps aux | grep gradlew 
~# kill <PID>
~# cd /apps/springboots && nano ./src/main/resources/application.properties
...
spring.datasource.url=jdbc:mysql://[team_fastapi_spring-db_mysql_8-1]:3306/cocolang
...
remote.server.url=http://[34.64.96.146]:8000/images/
/apps/springboots# chmod +x ./gradlew && nohup ./gradlew bootRun & 
outside_docker:~$ wget http://localhost:8080
```

### DNS management
```
@https://dns.gabia.com/
```
### start server with nginx in GCP
```
~$ sudo nano /etc/nginx/sites-available/default
...
server {
    listen 80;
    server_name your_domain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

server {
    listen 8001;
    server_name your_domain.com;

    location / {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
...
~$ sudo systemctl restart nginx
```
## GoormIDE
- https://ide.goorm.io/
### Apply spring-boot on html/CSS Container : [offical](https://spring.io/guides/gs/spring-boot/)
#### install java 17
```
$ sudo apt-get update
$ sudo apt install -y ca-certificates-java
$ sudo apt-get install -y openjdk-17-jdk
$ java -version
openjdk version "17.0.5" ...
```
#### install As Maven
```
$ cd ..
$ bash
wget https://dlcdn.apache.org/maven/maven-3/3.8.7/binaries/apache-maven-3.8.7-bin.tar.gz
$ sudo tar xf ./apache-maven-3.8.7-bin.tar.gz -C /opt
$ sudo ln -s /opt/apache-maven-3.8.7 /opt/maven
$ export PATH=/opt/maven/bin:$PATH
$ mvn --version
Apache Maven 3.8.7 ...
$ vi ~/.bashrc       # add PATH
...                # press 'o'
export PATH=/opt/maven/bin:$PATH
:wq!
$ . ~/.bashrc 
$ cd ./project_springboots
$ mvn spring-boot:run      # 폴더 안에 pom.xml 있는지 확인 필요
```
#### install As Gradle
```
$ cd ..
$ wget https://services.gradle.org/distributions/gradle-8.1.1-bin.zip
$ sudo unzip -d /opt/gradle ./gradle-8.1.1-bin.zip
$ sudo vi /etc/profile.d/gradle.sh
export GRADLE_HOME=/opt/gradle/gradle-8.1.1
export PATH=${GRADLE_HOME}/bin:${PATH}
$ source /etc/profile.d/gradle.sh
$ gradle -v
Welcome to Gradle 8.8.1!
...
$ cd ./project_springboots
$ ./gradlew bootRun
```
### Setup Container
```
   - init script에서 service nginx starts 삭제
   - Change Container port 8080
```

- [update JDK](https://konkukcodekat.tistory.com/entry/%EA%B5%AC%EB%A5%B4%EB%AF%B8-JDK-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)
- [Maven version 에러 해결](https://shanepark.tistory.com/389)

### use MySQL 5.7
- refer : [offical](https://help.goorm.io/ko/goormide/18.faq/language-and-environment/mysql-workbench), [blog](https://velog.io/@yewon0804/%EA%B5%AC%EB%A6%84-IDE%EC%97%90%EC%84%9C-MySQL-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)

#### 접근 권한 및 PW 설정
```
$ service mysql restart
$ mysql -u root -p
Enter password :          # just Enter
mysql> select user, host from mysql.user;
...
| root             | localhost |
mysql> GRANT ALL ON *.* TO 'root'@'localhost';  // 권한 부여
mysql> UPDATE mysql.user SET authentication_string=PASSWORD('비밀번호') WHERE user='root';   # 비밀번호는 변경 필요
mysql> UPDATE mysql.user SET plugin="mysql_native_password" WHERE User='root';
mysql> FLUSH PRIVILEGES;
mysql> exit;
$ mysql -u root -p        
Enter password :          # 다른 점은 패스워드 입력 해야 접속 가능.
```

#### 원격 접속자 생성과 설정
```
$ mysql -u root -p
Enter password :
mysql> CREATE USER 'yojulab'@'%' IDENTIFIED BY '!yojulab*';
mysql> GRANT ALL PRIVILEGES ON *.* TO 'yojulab'@'%' WITH GRANT OPTION;
mysql> FLUSH PRIVILEGES;
```
#### 대소문자 구분 없게 설정 : lower_case_table_names을 1 
```
mysql> show variables like 'lower_case_table_names';
mysql> exit;
$ vi /etc/mysql/mysql.cnf
[mysqld]
lower_case_table_names=1
$ service mysql restart
```
#### 한글 포함된 Tables 생성 및 확인
- upload [ddl.sql](https://github.com/yojulab/learn_tools/blob/main/Databases/ddl.sql), [dml.sql](https://github.com/yojulab/learn_tools/blob/main/Databases/dml.sql) in goormIDE folder(ex. /workspace/dumps)
```
$ vi /etc/mysql/mysql.cnf
[client]
default-character-set=utf8

[mysqld]
collation-server = utf8_unicode_ci
character-set-server = utf8
skip-character-set-client-handshake
lower_case_table_names=1

[mysql]
default-character-set=utf8

[mysqldump]
default-character-set=utf8
$ mysql -u yojulab -p < ./DDL.sql
...
$ mysql -u yojulab -p < ./DML.sql
$ service mysql restart
$ mysql -u root -p
Enter password :
mysql> select * from db_yojulab.QUESTIONS_LIST ;
...
| Q5     | 해당 매장을 다음에도 재방문 하실 의향이 있으십니까?       | 5 |
...
mysql> exit;
```

## heroku
- [offical deploying spring boot](https://devcenter.heroku.com/articles/deploying-spring-boot-apps-to-heroku)
- **[with springboot](https://jgeun97.tistory.com/103)**
- [with springboot](https://doinge-coding.tistory.com/78)
