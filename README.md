# Домашнее задание к занятию "Базы данных" - Котуков Евгений

### Чек-лист готовности к практическому заданию
Изучены лонгриды:
* Введение в реляционные базы данных
* Работа с SQL
* Проектирование и развёртывание баз данных

Выполнить это задание вам поможет пример из раздела «Проектирование схемы БД» в лонгриде «Проектирование и развёртывание баз данных».

### Легенда

Заказчик передал вам [файл в формате Excel](https://github.com/netology-code/sdb-homeworks/blob/main/resources/hw-12-1.xlsx), в котором сформирован отчёт.

На основе этого отчёта нужно выполнить следующие задания.

### Задание 1

Опишите не менее семи таблиц, из которых состоит база данных. Определите:

- какие данные хранятся в этих таблицах,
- какой тип данных у столбцов в этих таблицах, если данные хранятся в PostgreSQL.

Начертите схему полученной модели данных. Можете использовать онлайн-редактор: https://app.diagrams.net/

Этапы реализации:
1.	Внимательно изучите предоставленный вам файл с данными и подумайте, как можно сгруппировать данные по смыслу.
2.	Разбейте исходный файл на несколько таблиц и определите список столбцов в каждой из них.
3.	Для каждого столбца подберите подходящий тип данных из PostgreSQL.
4.	Для каждой таблицы определите первичный ключ (PRIMARY KEY).
5.	Определите типы связей между таблицами.
6.	Начертите схему модели данных.
На схеме должны быть чётко отображены:
   - все таблицы с их названиями,
   - все столбцы  с указанием типов данных,
   - первичные ключи (они должны быть явно выделены),
   - линии, показывающие связи между таблицами.

**Результатом выполнения задания** должен стать скриншот получившейся схемы базы данных.

### Решение:

<img src = "img/12-011.png" width = 80%>

## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению. Вы можете их выполнить, если хотите глубже и шире разобраться в материале.


### Задание 2*

1. Разверните СУБД Postgres на своей хостовой машине, на виртуальной машине или в контейнере docker.
2. Опишите схему, полученную в предыдущем задании, с помощью скрипта SQL.
3. Создайте в вашей полученной СУБД новую базу данных и выполните полученный ранее скрипт для создания вашей модели данных.

В качестве решения приложите SQL скрипт и скриншот диаграммы.

Для написания и редактирования sql удобно использовать  специальный инструмент dbeaver.

### Решение:

<img src = "img/12-012.png" width = 80%>

```
CREATE TABLE department_types (
    id   SERIAL      PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE departments (
    id                 SERIAL       PRIMARY KEY,
    name               VARCHAR(255) NOT NULL UNIQUE,
    department_type_id INT          NOT NULL
        REFERENCES department_types(id) ON DELETE RESTRICT
);

CREATE TABLE positions (
    id    SERIAL       PRIMARY KEY,
    title VARCHAR(200) NOT NULL UNIQUE
);

CREATE TABLE branches (
    id      SERIAL       PRIMARY KEY,
    city    VARCHAR(100) NOT NULL,
    region  VARCHAR(150) NOT NULL,
    address VARCHAR(300) NOT NULL
);

CREATE TABLE employees (
    id             SERIAL         PRIMARY KEY,
    last_name      VARCHAR(100)   NOT NULL,
    first_name     VARCHAR(100)   NOT NULL,
    middle_name    VARCHAR(100),
    hire_date      DATE           NOT NULL,
    salary         NUMERIC(12, 2) NOT NULL CHECK (salary >= 0),
    position_id    INT            NOT NULL
        REFERENCES positions(id)    ON DELETE RESTRICT,
    department_id  INT            NOT NULL
        REFERENCES departments(id)  ON DELETE RESTRICT,
    branch_id      INT            NOT NULL
        REFERENCES branches(id)     ON DELETE RESTRICT
);

CREATE TABLE projects (
    id   SERIAL       PRIMARY KEY,
    name VARCHAR(300) NOT NULL UNIQUE
);

CREATE TABLE employee_projects (
    id          SERIAL PRIMARY KEY,
    employee_id INT    NOT NULL
        REFERENCES employees(id) ON DELETE CASCADE,
    project_id  INT    NOT NULL
        REFERENCES projects(id)  ON DELETE CASCADE,
    UNIQUE (employee_id, project_id)
);
```