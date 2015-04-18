JADO Sonarqube Setting
===
sonarqube : http://www.sonarqube.org

#### 1. 소나르큐브 서버를 설치해 주세요
[sonar 설치](http://docs.sonarqube.org/display/SONAR/Installing)

#### 2. 압축을 풀고 /etc/sonarqube 라고 이름 바꿔 저장 해 주세요
````
mv [소나르 파일위치] /etc/sonarqube
````

#### 3. 소나르 큐브서버를 돌려 주세요
````
/etc/sonarqube/bin/macosx-universal-64/sonar.sh start
/etc/sonarqube/bin/macosx-universal-64/sonar.sh stop(서버 끄고 싶을때!)
````

#### 4. 이제 이클립스로 가서 소나르 플러그인을 설치해 줘요
````
맨위에 Help -> eclipse marketplace 클릭
sonarqube 검색 해서 설치!
이클립스 껏다 키기
````

#### 5. 소나르를 내 프로젝트에 먹여줘요
> pom.xml에 plugins 에 plugin을 넣어주세요
````
<!-- To use the plugin goals in your POM or parent POM -->
    <plugins>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>sonar-maven-plugin</artifactId>
        <version>2.5</version>
      </plugin>
      ...
    </plugins>
````

#### 6. maven을 build 해주세요
````
goal -> sonar:sonar
````

#### 7. sonar내용 저장하기 위해 mysql을 설치해야 해요 
````
mysql -u root -p
create database sonar
create user sonar identified by '비밀번호'
grant all privileges on sonar.* to 'sonar'@'%'
flush privileges
````

#### 8. DB CONFIG 정보를 maven에 저장 해요!
>(pom.xml에 추가 해도 됩니다.) <br>
vi ~/.m2/settings.xml
````
<profiles>
	<profile>
	<id>sonar</id>
	<properties>
		<sonar.jdbc.url>jdbc:mysql://localhost:3306/sonar?rewriteBatchedStatements=true</sonar.jdbc.url>
		<sonar.jdbc.username>sonar</sonar.jdbc.username>
		<sonar.jdbc.password>비밀번호</sonar.jdbc.password>
	</properties>
	</profile>
</profiles>	
````


#### 8. maven build 를 다시 해주세요
````
goal -> sonar:sonar
````

#### 9. 완성!
>localhost:9000으로 들어가 보세요 와~~~~ 


 