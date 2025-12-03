# MySQL 초기화 쿼리

- DB
    - [생성](#db-생성)
- 테이블
    - [생성](#테이블-생성)
    - [기본키](#기본키-설정)
    - [외래키](#외래키-설정)
- 계정
    - [생성](#계정-생성)
    - [권한](#계정-권한)

<!-- - 뷰 -->

---

## ERD

![ERD](image/PhotoBox.png)

---

## DB 생성

```mysql
CREATE DATABASE photobox DEFAULT CHARACTER SET utf8mb4;
```

---

## 테이블 생성

```mysql
CREATE TABLE `video`
(
    `index`     INT          NOT NULL,
    `uuid`      CHAR(36)     NOT NULL,
    `download`  INT          NOT NULL DEFAULT 0,
    `video_url` VARCHAR(255) NULL
);

CREATE TABLE `picture`
(
    `index`       INT          NOT NULL,
    `uuid`        CHAR(36)     NOT NULL,
    `frame_type`  INT          NOT NULL,
    `download`    INT          NOT NULL DEFAULT 0,
    `picture_url` VARCHAR(255) NULL
);

CREATE TABLE `log`
(
    `_id`        INT         NOT NULL DEFAULT AUTO_INCREMENT,
    `uuid`       CHAR(36)    NOT NULL,
    `created_at` DATE        NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `log`        VARCHAR(30) NOT NULL,
    `value`      TEXT        NOT NULL
);

CREATE TABLE `frame`
(
    `frame_type`   INT          NOT NULL,
    `frame_url`    VARCHAR(255) NULL,
    `is_shareable` BOOLEAN      NOT NULL DEFAULT TRUE,
    `used_count`   INT          NOT NULL DEFAULT 0,
    `created_by`   VARCHAR(36)  NOT NULL DEFAULT "sysadmin",
    `created_at`   DATE         NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE `management`
(
    `uuid`        CHAR(36) NOT NULL,
    `is_alive`    BOOLEAN  NOT NULL DEFAULT TRUE,
    `max_index`   INT      NOT NULL,
    `print_count` INT      NOT NULL DEFAULT 0,
    `created_at`  DATE     NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 기본키 설정

```mysql
ALTER TABLE `video`
    ADD CONSTRAINT `PK_VIDEO` PRIMARY KEY (`index`, `uuid`);

ALTER TABLE `picture`
    ADD CONSTRAINT `PK_PICTURE` PRIMARY KEY (`index`, `uuid`);

ALTER TABLE `log`
    ADD CONSTRAINT `PK_LOG` PRIMARY KEY (`_id`);

ALTER TABLE `frame`
    ADD CONSTRAINT `PK_FRAME` PRIMARY KEY (`frame_type`);

ALTER TABLE `management`
    ADD CONSTRAINT `PK_MANAGEMENT` PRIMARY KEY (`uuid`);
```

---

## 외래키 설정

```mysql
ALTER TABLE `video`
    ADD CONSTRAINT `FK_picture_TO_video_1` FOREIGN KEY (`index`)
        REFERENCES `picture` (`index`);

ALTER TABLE `video`
    ADD CONSTRAINT `FK_picture_TO_video_2` FOREIGN KEY (`uuid`)
        REFERENCES `picture` (`uuid`);

ALTER TABLE `picture`
    ADD CONSTRAINT `FK_management_TO_picture` FOREIGN KEY (`uuid`)
        REFERENCES `management` (`uuid`);

ALTER TABLE `picture`
    ADD CONSTRAINT `FK_frame_TO_picture` FOREIGN KEY (`frame_type`)
        REFERENCES `frame` (`frame_type`);

ALTER TABLE `log`
    ADD CONSTRAINT `FK_management_TO_log` FOREIGN KEY (`uuid`)
        REFERENCES `management` (`uuid`);
```

---

## 계정 생성

### 원격 어드민 계정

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

---

## 계정 권한

### 원격 어드민 계정

```mysql
GRANT SUPER ON *.* TO 'sysadmin'@'%';
```

### 클라이언트(앱) 계정

```mysql
GRANT SELECT, INSERT, UPDATE ON photobox.* TO 'client'@'%';
```

### 모리터링 계정

```mysql
GRANT SELECT ON photobox.* TO 'viewer'@'%';
```

---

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

---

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
