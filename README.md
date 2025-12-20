# Лабораторная работа №2 по курсу "Архитектура корпоративных систем"
**Выполнили:** студенты группы 6131-010402D _Маслюк Александр_:blush: и _Юдина Алёна_:blush:.

## Application using Spring Framework
### Общая задача
Нужно разработать приложение, используя общую архитектуру и технологии Spring. Оно должно содержать три уровня (данные, логика, представление) и обеспечивать работу с базой данных.

### Задание 1
В качестве предметной области была выбрана та же, что и в ЛР№1 - **образование в сфере танцев**.

Ниже представлен скрипт для создания таблиц dance_lesson и dance_teacher:

```
CREATE TABLE dance_teacher (
    teacher_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age BIGINT,
    phone VARCHAR(25)
);

CREATE TABLE dance_lesson (
    lesson_id SERIAL PRIMARY KEY,
    style VARCHAR(100) NOT NULL,
    level VARCHAR(100) NOT NULL,
    schedule  VARCHAR(200),
    teacher_id BIGINT NOT NULL,
    CONSTRAINT fk_teacher
        FOREIGN KEY (teacher_id)
        REFERENCES Teacher (teacher_id)
        ON DELETE CASCADE
);
```

### Задание 2
В файле `application.properties` прописаны параметры конфигурации для подключения к базе данных PostgreSQL. Реализованы две (модели данных) сущности: **DanceLesson** и **DanceTeacher**.

Для каждой из сущностей были созданы с аннотациями для Hibernate:

Аннотации `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@ManyToOne`, `@OneToMany`, и `@JoinColumn` были использованы для работы с Hibernate.
Для **DanceLesson** и **DanceTeacher** указаны связи между сущностями: в **DanceLesson** — связь `@ManyToOne` с DanceTeacher, в **DanceTeacher** — связь `@OneToMany` с DanceLesson.

### Задание 3
Сервисный слой был реализован с использованием `@Service` аннотации для обеспечения бизнес-логики. Также созданы сервисы DanceLessonService и DanceTeacherService, которые используют репозитории для работы с базой данных.

### Задание 4
Web-слой был реализован с использованием Spring MVC. Были созданы контроллеры для обработки запросов и отображения данных в представлениях. Контроллеры используют аннотацию `@Controller` и методы с аннотациями `@GetMapping` и `@PostMapping`.

### Задание 5
Все части приложения были объединены:

- **Data Layer:** сущности и репозитории были настроены для работы с Hibernate и базой данных.
- **Business Layer:** сервисы реализуют бизнес-логику.
- **View Layer:** контроллеры обеспечивают взаимодействие с пользователем, а представления отображают данные.

Чтобы запустить приложение нужно использовать `mvn clean package`, после чего, по аналогии с первой работой, запустить GlassFish и проделать все шаги по добавлению и дальнейшему запуску `.war` файла.

После запуска можно увидеть следующее:
<img width="1138" height="403" alt="image" src="https://github.com/user-attachments/assets/5abb0a3d-7409-42a7-8e85-cd7211fbb7c9" />


Соответсвенно, можно перейти по ссылкам, где отображаются данные по занятиям или педагогам.
<img width="1164" height="814" alt="image" src="https://github.com/user-attachments/assets/af9cfde7-5eb1-4159-9195-c6d00ffab98e" />
<img width="1197" height="752" alt="image" src="https://github.com/user-attachments/assets/e9a53d7f-54d2-43ed-87d0-74f89ec9954f" />


Также можно опробовать функционал с добавлением новых записей в таблицы.

Для начала добавим нового педагога и проверим обновление записи в PostgeSQL:
<img width="1208" height="753" alt="image" src="https://github.com/user-attachments/assets/b63519a7-ab0f-4f85-bf44-dfc3b70e2b4d" />
<img width="1069" height="736" alt="image" src="https://github.com/user-attachments/assets/bc7d7656-935c-474e-bfc8-eff91def05eb" />
<img width="794" height="270" alt="image" src="https://github.com/user-attachments/assets/d621e558-f00d-443a-b97d-5f9fda7838e4" />

Удалим одного из добавленных ранее педагогов - `Masliuk` и изменим номер телефона у педагога `Galanov`
<img width="818" height="755" alt="image" src="https://github.com/user-attachments/assets/831a6ea9-b859-4cb8-b9fa-509460fe8956" />
<img width="569" height="317" alt="image" src="https://github.com/user-attachments/assets/6fa598db-8357-4040-90f9-b3ede071fe21" />

Добавим новому педагогу занятие:
<img width="1045" height="696" alt="image" src="https://github.com/user-attachments/assets/18ee08a1-e7cb-4457-83aa-2ee5b9655bfe" />
<img width="1146" height="744" alt="image" src="https://github.com/user-attachments/assets/30392bcc-023f-4bb7-b407-eb498de4ad17" />
<img width="742" height="300" alt="image" src="https://github.com/user-attachments/assets/b8b7ec08-663f-49e4-8cb6-312c37506bac" />

Удаление и изменение занятий работает аналогично!

**Всё работает, ура!**:sunglasses:









