# MySQL 초기화 쿼리문

## ERD

![ERD]()

## 테이블

## 계정

### user 계정 (삭제 예정)

```mysql
CREATE USER 'user'@'%'
    IDENTIFIED BY 'yourPassword'
    REQUIRE NONE
    PASSWORD EXPIRE INTERVAL 30 DAY
    ACCOUNT UNLOCK
    PASSWORD REUSE INTERVAL DEFAULT
    PASSWORD REQUIRE CURRENT DEFAULT;
```

### 원격 제어 시스템 어드민 계정

<!-- 더 높은 보안으로 변경 필요-->

```mysql
CREATE USER 'sysadmin'@'%'
    IDENTIFIED BY 'yourpassword'
    REQUIRE NONE
    PASSWORD EXPIRE INTERVAL 30 DAY
    ACCOUNT UNLOCK
    PASSWORD REUSE INTERVAL DEFAULT
    PASSWORD REQUIRE CURRENT DEFAULT;
```

### 클라이언트(앱) 계정

```mysql
CREATE USER 'client'@'%'
    IDENTIFIED BY 'yourpassword'
    REQUIRE NONE
    PASSWORD EXPIRE INTERVAL 30 DAY
    ACCOUNT UNLOCK
    PASSWORD REUSE INTERVAL DEFAULT
    PASSWORD REQUIRE CURRENT DEFAULT;
```

### 모리터링 계정

```mysql
CREATE USER 'viewer'@'%'
    IDENTIFIED BY 'yourpassword'
    REQUIRE NONE
    PASSWORD EXPIRE INTERVAL 30 DAY
    ACCOUNT UNLOCK
    PASSWORD REUSE INTERVAL DEFAULT
    PASSWORD REQUIRE CURRENT DEFAULT;
```

## 사용한 컴포넌트

### validate_password

```mysql
INSTALL COMPONENT 'file://component_validate_password';
```

```mysql
+-------------------------------------------------+-----------------------------+
| Variable_name                                   | Value                       |
+-------------------------------------------------+-----------------------------+
| validate_password.changed_characters_percentage | 0                           |
| validate_password.check_user_name               | ON                          |
| validate_password.dictionary_file               | prohibitive_dictionary.data |
| validate_password.length                        | 8                           |
| validate_password.mixed_case_count              | 2                           |
| validate_password.number_count                  | 2                           |
| validate_password.policy                        | STRONG                      |
| validate_password.special_char_count            | 2                           |
+-------------------------------------------------+-----------------------------+
```

## 참고 쿼리

비밀번호 변경

```mysql
alter user 'user'@'%' identified by 'new password';
```

유저 조회

```mysql
SELECT user, host
FROM mysql.user
WHERE user LIKE '%';
```
