# Filmorate

**Filmorate** — REST API для работы с фильмами и пользователями. Учебный проект, выполненный в рамках курса Java-разработки Яндекс.Практикум. Пользователи могут добавлять фильмы, ставить лайки, добавлять друзей и просматривать рейтинги.

## 🗄 Схема базы данных
Ссылка на интерактивную диаграмму: [dbdiagram.io](https://dbdiagram.io/d/6a60e2d3067336e1ded1e92c)

### Таблицы

**users (Пользователи)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Уникальный идентификатор пользователя |
| email | VARCHAR(255) | NOT NULL, UNIQUE | Электронная почта |
| login | VARCHAR(255) | NOT NULL, UNIQUE | Логин пользователя |
| name | VARCHAR(100) | NULL | Имя пользователя |
| birthday | DATE | NOT NULL | Дата рождения |

**films (Фильмы)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Уникальный идентификатор фильма |
| name | VARCHAR(255) | NOT NULL | Название фильма |
| description | VARCHAR(200) | NULL | Описание фильма |
| release_date | DATE | NOT NULL | Дата релиза |
| duration | BIGINT | NOT NULL | Продолжительность в минутах |
| mpa_rating_id | INTEGER | FOREIGN KEY → mpa_ratings(id) | Идентификатор рейтинга MPA |

**genres (Жанры)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | Уникальный идентификатор жанра |
| name | VARCHAR(50) | NOT NULL, UNIQUE | Название жанра |

**mpa_ratings (Рейтинги MPA)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | Уникальный идентификатор рейтинга |
| name | VARCHAR(10) | NOT NULL, UNIQUE | Название рейтинга |

**film_genre (Связь фильмов и жанров)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| film_id | BIGINT | PRIMARY KEY, FOREIGN KEY → films(id) | Идентификатор фильма |
| genre_id | INTEGER | PRIMARY KEY, FOREIGN KEY → genres(id) | Идентификатор жанра |

**film_likes (Лайки фильмов)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| film_id | BIGINT | PRIMARY KEY, FOREIGN KEY → films(id) | Идентификатор фильма |
| user_id | BIGINT | PRIMARY KEY, FOREIGN KEY → users(id) | Идентификатор пользователя |

**friendship (Дружба)**
| Колонка | Тип | Ограничения | Описание |
|---------|-----|-------------|----------|
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | Уникальный идентификатор записи |
| requester_id | BIGINT | NOT NULL, FOREIGN KEY → users(id) | Идентификатор пользователя, отправившего запрос |
| addressee_id | BIGINT | NOT NULL, FOREIGN KEY → users(id) | Идентификатор пользователя, получившего запрос |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'PENDING' | Статус дружбы |

## 🛠 Стек технологий
- **Java 21**
- **Spring Boot 3.5**
- **Spring JDBC** (работа с БД через `JdbcTemplate`, `RowMapper`)
- **H2 Database** (файловая, в Docker — с volume)
- **Logbook** (HTTP-логирование запросов)
- **Lombok**
- **JUnit 5, Mockito, AssertJ** (тесты)
- **Checkstyle** (контроль стиля кода)
- **Docker, Docker Compose**

## 🚀 Как запустить

### Вариант 1: Docker (рекомендуется)
```bash
mvn clean package -DskipTests
docker-compose up -d --build
