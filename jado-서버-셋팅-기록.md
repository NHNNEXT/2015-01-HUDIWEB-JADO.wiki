JADO Server Setting
===
서버 : Ubuntu 12.04.1 LTS


#### 1. 언제나 설레는 서버로의 첫 접속
```
ssh root@아이피
```

#### 2. 첫 접속후 새로운 사용자를 생성!
root로 서버에 계속 접속하면 위험하지요~
```
adduser ubuntu에서_사용할_사용자_계정_이름
```

#### 3. root 비밀번호를 변경!
메일로 받은 임시 비밀번호는 계속 사용하면 안됩니다요!
```
passwd
```

#### 4. 패키지 인덱스 정보 업데이트!
새로운 버전의 패키지들을 이용하자구요~
```
sudo apt-get update
```

#### 5. 설치된 패키지 업그레이드
기본적으로 설치되어 있는 패키지 친구들도 모두 새버전으로 업그레이드~
```
sudo apt-get upgrade
```

#### 6. 우리는 JAVA가 필요해~
JDK를 설치할꺼에요~

> apt-get(Advanced Packaging Tool) 패키지 도구를 통해 Sun JDK를 쉽게 설치할 수 있게 해주던 repository의 지원이 중단되었어요 ㅠㅠ
<br>그래서 apt-get을 이용하여 JDK를 쉽게 다운로드 받기 위해서는 새로운 repository를 추가해 주어야 해요

```
sudo add-apt-repository ppa:webupd8team/java
```

>그런데 새로운 repository를 추가하기 위해서 사용하는 add-apt-repository명령어가 실행되지 않을수도 있어요!
<br>그러면 아래 명령어를 통해서 add-apt-repository를 사용할 수 있도록 해주는 프로그램을 먼저 설치해야해요~

```
apt-get install python-software-properties 
```

>새로운 repository 등록에 성공하면 패키지 인덱스 정보를 업데이트 해주어요~

```
sudo apt-get update
```

> 이제 JDK를 설치할 수 있어요!
<br> 원하는 JAVA 버전을 선택할 수 있어요 ~

```
sudo apt-get install oracle-java8-installer
sudo apt-get install oracle-java7-installer
sudo apt-get install oracle-java6-installer
```

> JDK가 잘 설치되었는지 확인해 볼까요?

```
java -version
```

#### 7. 우리는 Maven도 필요해~
Maven을 설치할꺼에요~

```
sudo apt-get install maven
```

> Maven이 잘 설치되었는지 확인 

```
mvn -v
```

#### 8. 우리는 git 까지 필요해
Git을 설치할꺼에요~

```
sudo apt-get install git
```

> git이 잘 설치되었는지 확인

```
git --version
```

#### 9. 우와 톰캣도 설치하래요 :)
톰캣을 설치할꺼에요~

> 먼저 톰캣 파일을 다운로드 받기위해 URL을 찾아야 해요

```
1. http://tomcat.apache.org/ 접속
2. Download로 이동
3. Binary Distributions -> Core -> tar.gz 에서 오른쪽 클릭하여 파일링크 추출
우리는 8.0.20 버전을 사용하였어요!
(http://mirror.apache-kr.org/tomcat/tomcat-8/v8.0.20/bin/apache-tomcat-8.0.20.tar.gz)
```

> 리눅스 사용자 계정의 Home에다가 tomcat을 다운로드 받을꺼에요

```
1. 리눅스 계정의 Home으로 가서
[명령어] cd ~

2. 파일을 다운로드 받아요
[명령어] wget http://오른쪽 클릭을 통해 알아낸 톰캣파일 다운로드 파일 링크.tar.gz

위 명령어는 "지금 현재 위치에 해당 URL에 있는 파일을 다운로드 해주세요" 라는 뜻을 가지고 있어요

3. 다운로드 받은 파일의 압축을 풀어요
[명령어] tar -xvzf apache-tomcat-8.0.20.tar.gz

4. 길고 못생긴 apache-tomcat-8.0.20 폴더명을 이쁘게 바꾸어 보아요
[명령어] mv apache-tomcat-8.0.20 tomcat

위 명령어는 "apache-tomcat-8.0.20라는 폴더의 이름을 tomcat으로 바꾸어 주세요" 라는 뜻을 가지고 있어요

> 우리팀의 경륜이는 이름을 바꾸기 싫다고 해요.
  그래서 우리팀은 tomcat 폴더명이 길쭉하게 생겼어요
```

> 톰캣 준비가 끝났어요! 이제 실행시켜 볼까요?

```
cd 톰캣이 위치하고 있는 경로/bin/
./startup.sh
```

> 톰캣의 초기페이지는 ip:8080으로 접속하면 볼 수 있어요!

```
인터넷 브라우저 주소창에 ip:8080 입력
```

> 어 그런데 브라우저 화면에 아무것도 표시되지 않는데요??
<br>회색 화면이 뜨는것으로 보아 서버에서 반응이 없는것 같아요

```
방화벽 설정이 의심되어요 
서버를 어디선가 구해다 주신 자바지기 교수님께서 어디선가
22번이랑 80포트만 사용하라고 말씀하셨던것 같아요
```

> 우분투에서는 무척 어렵다는 iptables 대신 ufw라는 좀 쉬운 방화벽을 사용할 수 있게 해주어요

```
1. 방화벽 포트를 열어보아요
[명령어] sudo ufw allow 80
위 명령어는 "이 서버에 80포트로 접속하는 컴퓨터들과 통신할 수 있게 허락해 주세요" 라는 뜻을 가지고 있어요
(잉 근데 우리서버는 이미 열려있었어요)

2. 그래서 다시 닫았야 했어요
[명령어] sudo ufw delete allow 80

위 명령어는 " '이 서버에 80포트로 접속하는 컴퓨터들과 통신할 수 있게 허락해 주세요'라고 부탁했던것 취소해주세요" 라는 뜻을 가지고 있어요

3. 이미 열려있는 포트를 열고나서 깜짝 놀란 우리 팀은 현재 방화벽의 설정값을 보고싶었어요
[명령어] sudo ufw status
위 명령어는 "현재 방화벽 설정값을 보여주세요" 라는 뜻을 가지고 있어요

우리팀 서버는 22, 80, 443번 포트만 열려있대요
```

> 443포트는 어떤 일을 하는 포트에요?

```
https 통신을 위한 기본 포트 번호에요
```

> 방화벽을 의심해보길 잘한것 같아요
<br>방화벽 설정을 확인해 보니 8080번 포트로는 컴퓨터들끼리 통신할 수 없대요! 
<br>
<br>그런데 어떻게 하죠?
<br>서버를 어디선가 구해다 주신 자바지기 교수님께서 8080번 포트를 사용하지 말라고 하셔요

> 톰캣한테 앞으로는 8080번 포트 통신하지 말고 80번 포트로 통신해달라고 부탁을 해야해요

```
1. 톰캣을 다운로드 받아 두었던 곳으로 가서
[명령어] cd 톰캣이 위치하고 있는 경로/conf/

2. server.xml을 수정해요
[명령어] vi server.xml

70번째 줄 근처에 있는 8080이라는 숫자를 80으로 바꾸어 주어요

3. 톰캣을 재실행 시키면 앞으로는 톰캣이 80번 포트로 통신할꺼에요
[명령어] cd 톰캣이 위치하고 있는 경로/bin/
[명령어] ./shutdown.sh
[명령어] ./startup.sh
```

#### 10. 마지막으로 MySQL을 설치해볼까요?
MySQL을 설치할꺼에요~

```
[주의!] 설치중에 설정하는 비밀번호를 잘 기억해두세요!
sudo apt-get install mysql-server
```

> MySQL 설치가 끝나면 MySQL 서버에 접근해 보아요

```
mysql -u root -p

비밀번호 입력 문구가 나오면 설치중에 설정했던 비밀번호 입력하면 되요
```

> root로 MySQL에 계속 접속하면 위험하지요~
<br>MySQL 사용자를 새로 생성해 보아요

```
create user 'DB사용자명'@'접근가능범위' identified by '사용할비밀번호'

DB사용자명 : 사용하고 싶은 DB사용자 명
접근가능범위 : 동일 서버내에서만 DB접근을 허용하고 싶으면 localhost를
            서버 외부에서도 DB접근을 허용하고 싶으면 %를 입력하면 되요
            mySQLWorkBench나 Sequel Pro와 같은 프로그램을 이용해서
            DB에 접근하려면 %를 사용해야 해요

            (우리팀은 DB통신을 위한 기본 포트번호 3306번을 사용할 수 없어서
             mySQLWorkBench나 Sequel Pro와 같은 프로그램을 이용할 수 없어요)

사용할 비밀번호 : 사용하고 싶은 DB사용자 명을 이용하여 로그인 할 때 사용할 비밀번호
```

> 데이터 베이스를 생성해 보아요

```
create database 사용할_DB명;
```

> 새로 만든 데이터 베이스에 root가 아닌 다른 DB 사용자가 접근 가능하도록 권한을 주어요

```
grant all on DB명.* to 'DB사용자 명'@'DB사용자의_DB접근가능범위';
```

> 사용자를 추가, 삭제하거나 사용자 권한 등 변경된 사항을 적용시키기 위해 아래 명령어를 실행시켜요

```
flush privileges;
```


#### 11. MySQL 한글 데이터 입력 오류 수정
위에서 MySQL 설치하고 사용자 생성도 하고 DB권한도 주었어요
<br>앗! 그런데 한글 데이터를 입력하니 오류가 발생해요!!

> 한글 데이터 입력 오류 수정하기

```
1. my.cnf파일을 열어요
[명령어] vi /etc/mysql/my.cnf

컴퓨터 마다 my.cnf파일의 위치가 다를 수도 있어요

2. [client] 부분에 아래 내용을 추가해 주어요
default-character-set = utf8
 
3. [mysqld] 부분에 아래 내용을 추가해 주어요
init_connect = SET collation_connection = utf_general_ci
init_connect = SET NAMES utf8
character-set-server = utf8
collation-server = utf8_general_ci
 
4. [mysqldump] 부분에 아래 내용을 추가해 주어요
default-character-set = utf8

5. [mysql] 부분에 아래 내용을 추가해 주어요
default-character-set = utf8
```

> 수정이 끝났으면 MySQL을 재시작 해주어야 해요

```
sudo service mysql stop
sudo service mysql start
```

> mysql에 들어가서 utf-8 로 잘 바뀌어 있는지 확인
```
status
```

> 혹시 MySQL을 종료하고 시작할 때 아래와 같은 경고가 떠서 걱정이 된다면?
<br>sudo: unable to resolve host 어떤계정이름

```
1. 서버의(MySQL이 설치되어 있는 컴퓨터) hosts 파일을 수정해야 해요
[명령어] vi /etc/hosts

2. 아래 문구를 추가해 주어요
127.0.0.1 어떤계정이름
```

#### 12. ssh로 접속할때마다 아이피를 입력하려니까 힘들어요
host alias를 설정하면 되어요

```
1. 아래의 명령어를 입력해요
[명령어] sudo vi /etc/hosts

2. 아래 문구를 추가해 주어요
서버ip 서버별명

3. 저장하고 나와요

4. 앞으로는 서버에 접속할 때 아래와 같이 편하게 접속할 수 있어요
[과거에는]
ssh Linux사용자명@길고.긴.숫자로된.아이피주소

[앞으로는]
ssh Linux사용자명@서버별명
```

#### 13. 배포 자동화 시작하기
배포를 자동화 하기 위해서는 먼저 프로그램 소스가 필요하겠지요?
Git에서 소스를 가져올 폴더 생성해 보아요

> home 디렉토리에서

```
[명령어] mkdir sourceFromGit
[명령어] git clone https://github.com/NHNNEXT/2015-01-HUDIWEB-JADO.git JADO-FROM-GIT
```

#### 14. 배포 자동화를 위한 쉘 스크립트 작성
프로그램을 배포에 꼭 필요한 단순 반복 작업들이 있어요
이 작업을 아래 스크립트를 이용하면 쉽게 자동화 할 수 있어요

> shell script 파일을 만들어요 

```
vi deploy.sh
```

> 파일 내부에 아래 코드를 입력해요
<br>경로는 각자 서버 환경에 맞게 수정해 주셔야 해요

```
#!/bin/bash
clear
echo "=========================================="
echo "        배포 스크립트가 실행되다니!       "
echo "     새로운 기능개발이 완료되었군요!!     "
echo "           수고 많으셨습니다~~            "
echo "    지금부터 배포 작업을 시작하겠습니다   "
echo "=========================================="
echo ""
echo ""

echo "STEP 1 : Git에서 Source를 받아옵니다"
echo "##########################################"
echo ""
echo "Move To Git Source Folder"
cd sourceFromGit/JADO-FROM-GIT/
echo ""
echo "Pull code from Github"
git pull
echo ""
echo "Pull finished"
echo "##########################################"
echo "                           STEP 1 Finished"
echo " "
echo " "

echo "STEP 2 : Maven Build를 시작합니다"
echo "##########################################"
echo ""
echo "Build Start"
mvn clean package
echo ""
echo "Build Finished"
echo "##########################################"
echo "                           STEP 2 Finished"
echo " "
echo " "

echo "Back to the Home Directory"
cd ~
echo " "
echo " "
echo "STEP 3 : Tomcat Directory로 Build 결과 복사"
echo "##########################################"
echo ""
echo "Stop Tomcat"
./apache-tomcat-8.0.20/bin/shutdown.sh
echo ""
echo ""
echo "Sync Files"
rsync -avr --delete sourceFromGit/JADO-FROM-GIT/webapps apache-tomcat-8.0.20/webapps

# 기존 ROOT폴더를 제거하고 복사해온 폴더를 ROOT 폴더로 변경시킨다
cd apache-tomcat-8.0.20/webapps
rm -rf ROOT
mv webapps ROOT
cd ~

echo ""
echo ""
echo "Start Tomcat"
./apache-tomcat-8.0.20/bin/startup.sh
echo "##########################################"
echo "                           STEP 3 Finished"
echo ""
echo ""

echo "=========================================="
echo "                 배포 완료                "
echo "              수고하셨습니다              "
echo "=========================================="
```

#### 15. deploy.sh 실행하기
작성한 shell script를 실행시키기 위해서는 실행 권한이 필요해요

> 실행권한 추가는 아래 명령어를 통해 할 수 있어요

```
chmod 744 deploy.sh
```

#### 16. 배포하기
아래 명령어를 입력하면 자동으로 배포가 진행되어요

```
./deploy.sh
```

#### 17. 끝
기능이 추가되거나 코드가 수정되었을때 작업한 코드를 Github에 Push해두고
<br> 서버에 접속해서 Home directory에 있는 deploy.sh를 실행시키세요!
<br>자동으로 빌드를 진행한 후 서버에 배포를 진행합니다.

===
#### 문서정보
```
우분투 서버 셋팅하기 - JADO Server Setting
15.03.20

NHN NEXT
HUMAN DESIGN PROJECT
JADO팀 하태호
```
