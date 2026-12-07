# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration
# Name: BALAJI A
# Register Number: 212223040023

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM

### Step 1: Create a Spring Boot Project

Create a new Spring Boot project using **Spring Initializr**.

Add the following dependencies:

* Spring Web
* Spring Data JPA
* H2 Database or MySQL

### Step 2: Configure the Database

Configure the database connection and JPA settings in the `application.properties` file.

Configure:

* Database URL
* Database driver
* Hibernate DDL mode
* SQL query logging

### Step 3: Create the Movie Entity

Create a `Movie` entity class using the `@Entity` annotation.

Define the following fields:

* `id`
* `title`
* `genre`
* `year`
* `rating`

Use `@Id` and `@GeneratedValue` to configure the primary key.

### Step 4: Create MovieRepository

Create a repository interface that extends:

```java
JpaRepository<Movie, Long>
```

This provides built-in methods for performing database operations.

### Step 5: Create MovieController

Create a REST Controller using `@RestController`.

Map the controller to:

```text
/movies
```

Define REST endpoints for CRUD operations:

| HTTP Method | Endpoint       | Operation       |
| ----------- | -------------- | --------------- |
| `GET`       | `/movies`      | Get all movies  |
| `GET`       | `/movies/{id}` | Get movie by ID |
| `POST`      | `/movies`      | Add a movie     |
| `PUT`       | `/movies/{id}` | Update a movie  |
| `DELETE`    | `/movies/{id}` | Delete a movie  |

### Step 6: Run the Application

Run the Spring Boot application from the IDE or using Maven:

```bash
mvn spring-boot:run
```

### Step 7: Test the REST APIs

Use **Postman** or another REST API client to test the movie CRUD operations.

## PROGRAM CODE (Main Files):

### application.properties
```
spring.application.name=movies

spring.datasource.url=jdbc:mysql://localhost:3306/moviesdb
spring.datasource.username=root
spring.datasource.password=PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

### Movie.java
```
package com.example.movies.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.Data;

@Data
@Entity
public class Movies {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;

    public Movies(){}
}

```
### MovieRepository.java
```
package com.example.movies.repository;
import com.example.movies.entity.Movies;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movies,Long> {
}
```

### MovieController.java
```
package com.example.movies.controller;
import com.example.movies.entity.Movies;
import com.example.movies.repository.MovieRepository;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    private final MovieRepository movieRepository;

    public MovieController(MovieRepository movieRepository) {
        this.movieRepository = movieRepository;
    }

    @GetMapping
    public List<Movies> getAllMovies() {
        return movieRepository.findAll();
    }

    @GetMapping("/{id}")
    public Movies getMovieById(@PathVariable Long id) {
        return movieRepository.findById(id).orElse(null);
    }

    @PostMapping
    public Movies addMovie(@RequestBody Movies movie) {
        return movieRepository.save(movie);
    }

    @PutMapping("/{id}")
    public Movies updateMovie(@PathVariable Long id, @RequestBody Movies movie) {

        Movies existingMovie = movieRepository.findById(id).orElse(null);

        if (existingMovie != null) {
            existingMovie.setTitle(movie.getTitle());
            existingMovie.setGenre(movie.getGenre());
            existingMovie.setYear(movie.getYear());
            existingMovie.setRating(movie.getRating());

            return movieRepository.save(existingMovie);
        }

        return null;
    }

    @DeleteMapping("/{id}")
    public String deleteMovie(@PathVariable Long id) {

        movieRepository.deleteById(id);

        return "Movie deleted successfully";
    }
}
```

### OUTPUT:
#### POST:
<img width="1222" height="733" alt="image" src="https://github.com/user-attachments/assets/44a8bcf5-c3c1-4a5b-87a2-cceb697e7278" />

#### GET:
<img width="1440" height="900" alt="ex04get" src="https://github.com/user-attachments/assets/1828d55c-6939-43ac-8d69-875e2b882dd7" />

#### PUT:
<img width="1440" height="900" alt="ex04put" src="https://github.com/user-attachments/assets/136863ea-59df-41a9-aa6c-388e10ca543f" />

#### DELETE:
<img width="1440" height="900" alt="ex04delete" src="https://github.com/user-attachments/assets/1a0e624a-1e1d-46af-9fcb-ed82a86e31ca" />

#### SQL:
<img width="1212" height="725" alt="image" src="https://github.com/user-attachments/assets/ff3926b9-0f47-4da7-aae6-0dd7104369d4" />

## RESULT

Thus, the **Spring Boot application was successfully developed** to store and retrieve movie data using **Hibernate ORM** and expose the Movies database through **REST APIs**. CRUD operations were successfully performed using the defined REST endpoints.

