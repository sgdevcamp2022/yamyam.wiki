## 1. Template Convention
* Java : [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
* Python : 

<br><br>

## 2. Package Convention
패키지에 대한 컨벤션입니다. 패키지 구조, 패키지 네이밍 컨벤션 등을 결정합니다.

<br><br>

## 3. HTTP Spec Convention
* HTTP Header, Body 구조 컨벤션입니다.
* 기본적으로 `REST API` 원칙을 준수합니다. 

<br><br>

## 4. Test Convention
### Test_Naming
* [7-popular-unit-test-naming](https://dzone.com/articles/7-popular-unit-test-naming) 을 따릅니다.
* `MethodName_StateUnderTest_ExpectedBehavior` 방식을 따릅니다.
 * 예시 : `login_unmatchedPassword_fail()`

<br>

### Test Body
마틴 파울러가 제안한 given-when-then 패턴을 채택. 
[문서 링크](https://martinfowler.com/bliki/GivenWhenThen.html)
```
// given

// when

// then
```

<br><br>

## 5. Tech Stack
### 5.1 Language
* JAVA 17
* Python 3.10

### 5.2 DataBase
* postgreSQL 14.6
  * docker image: `docker pull postgres:14.6-alpine`
* redis 7.0.7
  * docker image: `docker pull redis:7.0.7`


### 5.3 Framework
* SpringBoot 3.0
* Django

### 5.4 Test
* jUnit5, AssertJ
* 

### 5.5 Logging
* Logback
* AWS CloudWatch

### 5.6 Documentation
* Swagger 
* Micro Service 들을 통합할 수 있는 방법을 찾아봐야함. -> API Gateway에서 통합?

### 5.7 Infra
* Nginx
* docker
* AWS EC2

### 5.8 ETC

### 5.9 추후 고려
* Log 분석 (ELK Stack)
