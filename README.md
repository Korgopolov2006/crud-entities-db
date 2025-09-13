# Система управления учебным процессом

## Описание

Веб-приложение для управления учебным процессом с использованием Spring Boot, JPA/Hibernate и PostgreSQL. Система включает в себя управление студентами, группами, курсами, преподавателями и адресами.

## Функциональность

### Сущности и связи

1. **Student (Студент)** - основная сущность
   - Связь 1:1 с Address (адрес)
   - Связь M:1 с Group (группа)
   - Связь M:M с Course (курсы)

2. **Group (Группа)**
   - Связь 1:M с Student

3. **Course (Курс)**
   - Связь M:M с Student
   - Связь M:M с Teacher

4. **Address (Адрес)**
   - Связь 1:1 с Student

5. **Teacher (Преподаватель)**
   - Связь M:M с Course

### Возможности системы

- ✅ **CRUD операции** для всех сущностей
- ✅ **Валидация данных** с помощью аннотаций (@NotBlank, @Size, @Email, @Pattern и др.)
- ✅ **Поиск и фильтрация** по различным полям
- ✅ **Пагинация** результатов
- ✅ **Сортировка** по всем полям
- ✅ **Логическое удаление** (soft delete)
- ✅ **Физическое удаление** (hard delete)
- ✅ **Выпадающие списки** для связанных сущностей
- ✅ **Современный UI** с Bootstrap 5

## Технологии

- **Backend**: Spring Boot 3.3.3, Spring Data JPA, Spring Web MVC
- **Database**: PostgreSQL
- **Frontend**: Thymeleaf, Bootstrap 5, Font Awesome
- **Validation**: Jakarta Validation
- **Build Tool**: Maven

## Требования

- Java 17+
- Maven 3.6+
- PostgreSQL 12+

## Установка и запуск

### 1. Настройка базы данных

Создайте базу данных PostgreSQL:

```sql
CREATE DATABASE testdb;
CREATE USER postgres WITH PASSWORD '123456789';
GRANT ALL PRIVILEGES ON DATABASE testdb TO postgres;
```

### 2. Настройка приложения

Отредактируйте файл `src/main/resources/application.yaml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/testdb
    username: postgres
    password: 123456789
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    database: postgresql
    database-platform: org.hibernate.dialect.PostgreSQLDialect
    show-sql: true
server:
  port: 8888
```

### 3. Запуск приложения

```bash
# Клонирование репозитория
git clone <repository-url>
cd project2

# Сборка проекта
mvn clean install

# Запуск приложения
mvn spring-boot:run
```

Приложение будет доступно по адресу: http://localhost:8888

## Структура проекта

```
src/
├── main/
│   ├── java/com/example/project2/
│   │   ├── controller/          # Контроллеры
│   │   ├── model/              # Модели данных (сущности)
│   │   ├── repository/         # JPA репозитории
│   │   ├── service/            # Бизнес-логика
│   │   └── Project2Application.java
│   └── resources/
│       ├── application.yaml    # Конфигурация
│       └── templates/          # HTML шаблоны
└── test/                       # Тесты
```

## API Endpoints

### Студенты
- `GET /students` - список студентов с фильтрацией и пагинацией
- `GET /students/new` - форма создания студента
- `POST /students/new` - создание студента
- `GET /students/edit/{id}` - форма редактирования студента
- `POST /students/edit/{id}` - обновление студента
- `POST /students/delete/{id}` - удаление студента
- `POST /students/restore/{id}` - восстановление студента

### Группы
- `GET /groups` - список групп
- `GET /groups/new` - форма создания группы
- `POST /groups/new` - создание группы
- `GET /groups/edit/{id}` - форма редактирования группы
- `POST /groups/edit/{id}` - обновление группы
- `POST /groups/delete/{id}` - удаление группы

### Курсы
- `GET /courses` - список курсов
- `GET /courses/new` - форма создания курса
- `POST /courses/new` - создание курса
- `GET /courses/edit/{id}` - форма редактирования курса
- `POST /courses/edit/{id}` - обновление курса
- `POST /courses/delete/{id}` - удаление курса

### Преподаватели
- `GET /teachers` - список преподавателей
- `GET /teachers/new` - форма создания преподавателя
- `POST /teachers/new` - создание преподавателя
- `GET /teachers/edit/{id}` - форма редактирования преподавателя
- `POST /teachers/edit/{id}` - обновление преподавателя
- `POST /teachers/delete/{id}` - удаление преподавателя

### Адреса
- `GET /addresses` - список адресов
- `GET /addresses/new` - форма создания адреса
- `POST /addresses/new` - создание адреса
- `GET /addresses/edit/{id}` - форма редактирования адреса
- `POST /addresses/edit/{id}` - обновление адреса
- `POST /addresses/delete/{id}` - удаление адреса

## Валидация

Система использует Jakarta Validation для валидации данных:

- `@NotBlank` - поле не может быть пустым
- `@Size` - ограничение длины строки
- `@Email` - валидация email адреса
- `@Pattern` - валидация по регулярному выражению
- `@Min/@Max` - ограничение числовых значений
- `@Past/@PastOrPresent` - валидация дат
- `@DecimalMin/@DecimalMax` - ограничение десятичных чисел

## Особенности реализации

1. **Логическое удаление**: записи помечаются как удаленные (isDeleted = true), но остаются в базе данных
2. **Физическое удаление**: записи полностью удаляются из базы данных
3. **Каскадные операции**: при удалении связанных сущностей обновляются связи
4. **Транзакционность**: все операции выполняются в транзакциях
5. **Пагинация**: поддержка постраничного вывода результатов
6. **Сортировка**: возможность сортировки по любому полю
7. **Фильтрация**: поиск и фильтрация по различным критериям

## Лицензия

MIT License
