# Java Programming Lab Reports
### Lab Nos. 9–12

---

# Lab No: 09
## Title: Servlet + JSP + JDBC CRUD Operation (Student Records Management)

### Objective
- To understand how Servlet, JSP, and JDBC work together in the MVC architecture.
- To design and implement a web application that inserts and displays student records using a MySQL database.

### Theory
A dynamic web application combining **Servlet**, **JSP**, and **JDBC** typically follows the MVC pattern:
- **Model** — the database table (`Students`) and the data it holds.
- **Controller** — the Servlet, which receives HTTP requests, processes form data, and interacts with the database via JDBC.
- **View** — the JSP page, which renders the retrieved data as HTML for the user.

Setup requires:
1. Creating the database `student_db` and table `Students (id, name, cgpa)`.
2. Configuring a Dynamic Web Project with the servlet mapped via `@WebServlet`.
3. Adding the MySQL JDBC driver to the project classpath.
4. Using the connection string `jdbc:mysql://localhost:3306/student_db`.

### Source Code

**AddStudentServlet.java** *(Controller — doPost)*
```java
import java.io.*;
import java.sql.*;
import jakarta.servlet.*;
import jakarta.servlet.http.*;
import jakarta.servlet.annotation.WebServlet;

@WebServlet("/addStudent")
public class AddStudentServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        int id = Integer.parseInt(request.getParameter("id"));
        String name = request.getParameter("name");
        double cgpa = Double.parseDouble(request.getParameter("cgpa"));

        String url = "jdbc:mysql://localhost:3306/student_db";
        String sql = "INSERT INTO Students (id, name, cgpa) VALUES (?, ?, ?)";

        try (Connection con = DriverManager.getConnection(url, "root", "password");
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setInt(1, id);
            ps.setString(2, name);
            ps.setDouble(3, cgpa);
            ps.executeUpdate();

            response.getWriter().println("Student added successfully!");
        } catch (SQLException e) {
            response.getWriter().println("Error: " + e.getMessage());
        }
    }
}
```

**viewStudents.jsp** *(View)*
```jsp
<%@ page import="java.sql.*" %>
<html>
<body>
<h2>Student Records</h2>
<table border="1">
<tr><th>ID</th><th>Name</th><th>CGPA</th></tr>
<%
    String url = "jdbc:mysql://localhost:3306/student_db";
    try (Connection con = DriverManager.getConnection(url, "root", "password");
         Statement st = con.createStatement();
         ResultSet rs = st.executeQuery("SELECT * FROM Students")) {

        while (rs.next()) {
%>
<tr>
    <td><%= rs.getInt("id") %></td>
    <td><%= rs.getString("name") %></td>
    <td><%= rs.getDouble("cgpa") %></td>
</tr>
<%
        }
    } catch (SQLException e) {
%>
<tr><td colspan="3">Error: <%= e.getMessage() %></td></tr>
<%
    }
%>
</table>
</body>
</html>
```

### Result / Output
```
Student added successfully!

Student Records
ID   Name    CGPA
101  Karim   3.75
102  Anika   3.90
```

### Discussion
The Servlet acts as the Controller, receiving POST data from an HTML form and using a `PreparedStatement` to safely insert it into the database (preventing SQL injection). The JSP page acts as the View, independently querying the same database and rendering results as an HTML table. This separation means the data-entry logic and the data-display logic can be modified independently — a core benefit of MVC.

### Conclusion
The lab successfully demonstrates a working CRUD-style flow using Servlet (Controller) + JDBC (Model access) + JSP (View), confirming the MVC separation of concerns in a Java web application.

---

# Lab No: 10
## Title: Spring Boot REST API with JPA/ORM

### Objective
- To build a RESTful web service using Spring Boot.
- To use Spring Data JPA for Object-Relational Mapping (ORM) instead of manual JDBC code.

### Theory
**Spring Boot** simplifies Java web development by auto-configuring dependencies and embedding a Tomcat server, so the application runs as a standalone executable JAR with no external deployment step.

Setup requires the Maven dependencies:
- `spring-boot-starter-web` — for building REST controllers and running the embedded Tomcat server.
- `spring-boot-starter-data-jpa` — for ORM support via Hibernate.
- MySQL connector — for database connectivity.

**JPA/ORM** maps Java objects (`@Entity` classes) directly to database tables, removing the need to write raw SQL for basic operations. A `JpaRepository` interface automatically provides CRUD methods (`save()`, `findAll()`, `findById()`, etc.).

### Source Code

**Student.java** *(Entity)*
```java
import jakarta.persistence.*;

@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private double cgpa;

    public Student() {}
    public Student(String name, double cgpa) {
        this.name = name; this.cgpa = cgpa;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getCgpa() { return cgpa; }
    public void setCgpa(double cgpa) { this.cgpa = cgpa; }
}
```

**StudentRepository.java**
```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

**StudentController.java** *(REST Controller)*
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/students")
public class StudentController {

    @Autowired
    private StudentRepository repository;

    @GetMapping
    public List<Student> getAllStudents() {
        return repository.findAll();
    }

    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return repository.save(student);
    }
}
```

### Result / Output
```
POST /students   { "name": "Rahim", "cgpa": 3.6 }
--> 200 OK  { "id": 1, "name": "Rahim", "cgpa": 3.6 }

GET /students
--> 200 OK  [ { "id": 1, "name": "Rahim", "cgpa": 3.6 } ]
```

### Discussion
Unlike the manual JDBC approach in Lab 9, Spring Boot + JPA eliminates boilerplate SQL: `JpaRepository` auto-generates the SQL for `save()` and `findAll()` based on the `@Entity` mapping. The `@RestController` exposes these operations as JSON HTTP endpoints, and the embedded Tomcat server means the whole layered architecture (Controller → Repository → Database) runs from a single `java -jar` command.

### Conclusion
The lab demonstrates how Spring Boot's layered architecture (Controller–Repository–Entity) combined with JPA/ORM drastically reduces the code required to expose database-backed REST APIs compared to raw Servlet/JDBC.

---

# Lab No: 11
## Title: Servlet CRUD — District Quiz Game (Crops, Geography, Institutions)

### Objective
- To design a database schema for a quiz application on local district topics.
- To implement quiz logic and persist player scores using Servlet + JDBC.

### Theory
The application needs two logical entities:
- **Questions** — holding MCQs categorized by topic (Crops / Geography / Institutions).
- **PlayerScore** — holding each player's name and final score.

Keeping these as separate tables follows normalization principles: the question bank is static reference data, while player scores are transactional records generated per play session.

### Database Schema
```sql
CREATE DATABASE quiz_db;

CREATE TABLE Questions (
    q_id INT PRIMARY KEY AUTO_INCREMENT,
    category VARCHAR(30),
    question_text VARCHAR(255),
    option_a VARCHAR(100),
    option_b VARCHAR(100),
    option_c VARCHAR(100),
    correct_option CHAR(1)
);

CREATE TABLE PlayerScore (
    player_id INT PRIMARY KEY AUTO_INCREMENT,
    player_name VARCHAR(50),
    final_score INT,
    played_on TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Source Code

**SaveScoreServlet.java**
```java
import java.io.*;
import java.sql.*;
import jakarta.servlet.*;
import jakarta.servlet.http.*;
import jakarta.servlet.annotation.WebServlet;

@WebServlet("/saveScore")
public class SaveScoreServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String name = request.getParameter("playerName");
        int score = Integer.parseInt(request.getParameter("finalScore"));

        String url = "jdbc:mysql://localhost:3306/quiz_db";
        String sql = "INSERT INTO PlayerScore (player_name, final_score) VALUES (?, ?)";

        try (Connection con = DriverManager.getConnection(url, "root", "password");
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setString(1, name);
            ps.setInt(2, score);
            ps.executeUpdate();

            response.getWriter().println("Score saved for " + name + ": " + score);
        } catch (SQLException e) {
            response.getWriter().println("Error: " + e.getMessage());
        }
    }
}
```

**QuizGame.java** *(Quiz logic)*
```java
import java.util.*;

class Question {
    String category, text, optionA, optionB, optionC, correctOption;

    public Question(String category, String text, String a, String b, String c, String correct) {
        this.category = category; this.text = text;
        this.optionA = a; this.optionB = b; this.optionC = c;
        this.correctOption = correct;
    }

    public boolean checkAnswer(String userAnswer) {
        return correctOption.equalsIgnoreCase(userAnswer);
    }
}

public class QuizGame {
    public static void main(String[] args) {
        List<Question> questions = new ArrayList<>();
        questions.add(new Question("Crops", "Which crop is Tangail known for?",
                "A) Jute", "B) Coffee", "C) Rice", "A"));
        questions.add(new Question("Geography", "Tangail lies in which division?",
                "A) Rajshahi", "B) Dhaka", "C) Khulna", "B"));
        questions.add(new Question("Institution", "Which is a famous institution in Tangail?",
                "A) Mirzapur Cadet College", "B) BUET", "C) DU", "A"));

        Scanner sc = new Scanner(System.in);
        int score = 0;

        for (Question q : questions) {
            System.out.println("[" + q.category + "] " + q.text);
            System.out.println(q.optionA);
            System.out.println(q.optionB);
            System.out.println(q.optionC);
            System.out.print("Your answer (A/B/C): ");
            String answer = sc.next();

            if (q.checkAnswer(answer)) {
                System.out.println("Correct!\n");
                score++;
            } else {
                System.out.println("Wrong. Correct answer: " + q.correctOption + "\n");
            }
        }

        System.out.println("Final Score: " + score + "/" + questions.size());
    }
}
```

### Result / Output
```
[Crops] Which crop is Tangail known for?
A) Jute
B) Coffee
C) Rice
Your answer (A/B/C): A
Correct!

Final Score: 3/3
Score saved for Karim: 3
```

### Discussion
The quiz logic layer (`Question`/`QuizGame`) is kept independent of persistence — it only checks answers and tallies a score in memory. Persistence is handled separately by `SaveScoreServlet`, which writes the final score to `PlayerScore` via a `PreparedStatement`. This separation makes it easy to reuse the quiz engine in a different front end (e.g., a JSP-based web quiz) without touching the database code.

### Conclusion
The lab demonstrates combining a custom object-oriented quiz engine with Servlet + JDBC persistence, along with a normalized schema design suited to a category-based MCQ game with score tracking.

---

# Lab No: 12
## Title: GoF Design Patterns — Creational and Structural

### Objective
- To study the 5 Creational and 7 Structural Gang-of-Four (GoF) design patterns.
- To implement the Singleton and Adapter patterns in Java.

### Theory

**Creational Patterns** (deal with object creation):
1. **Singleton** — Ensures a class has only one instance and provides a global access point.
2. **Factory Method** — Defines an interface for creating an object, letting subclasses decide the concrete class.
3. **Abstract Factory** — Provides an interface for creating families of related objects without specifying concrete classes.
4. **Builder** — Separates construction of a complex object from its representation for step-by-step building.
5. **Prototype** — Creates new objects by cloning an existing instance.

**Structural Patterns** (deal with object composition):
1. **Adapter** — Converts one interface into another that clients expect.
2. **Bridge** — Decouples an abstraction from its implementation so both can vary independently.
3. **Composite** — Composes objects into tree structures to treat individuals and compositions uniformly.
4. **Decorator** — Dynamically attaches extra responsibilities to an object.
5. **Facade** — Provides a simplified interface to a complex subsystem.
6. **Flyweight** — Shares fine-grained objects efficiently to save memory.
7. **Proxy** — Provides a surrogate to control access to another object.

### Source Code

**Singleton (thread-safe, double-checked locking)**
```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }

    public void showMessage() {
        System.out.println("Singleton instance: " + this.hashCode());
    }
}

public class Main {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstance();
        Singleton s2 = Singleton.getInstance();
        s1.showMessage();
        s2.showMessage();
    }
}
```

**Adapter**
```java
interface USPlug {
    String plugIn();
}

class EuropeanSocket {
    public String connect() {
        return "Connected via European 230V socket";
    }
}

class SocketAdapter implements USPlug {
    private EuropeanSocket europeanSocket;

    public SocketAdapter(EuropeanSocket europeanSocket) {
        this.europeanSocket = europeanSocket;
    }

    @Override
    public String plugIn() {
        return "Adapter converts -> " + europeanSocket.connect();
    }
}

public class Main {
    public static void main(String[] args) {
        USPlug plug = new SocketAdapter(new EuropeanSocket());
        System.out.println(plug.plugIn());
    }
}
```

### Result / Output
```
Singleton instance: 366712642
Singleton instance: 366712642
Adapter converts -> Connected via European 230V socket
```

### Discussion
Both `s1` and `s2` in the Singleton example print the **same** hash code, confirming only one instance exists across the application, even under concurrent access (guarded by `synchronized` + `volatile`). In the Adapter example, `SocketAdapter` lets client code depend only on the `USPlug` interface while internally delegating to the incompatible `EuropeanSocket` class — demonstrating how Adapter enables reuse of existing classes with mismatched interfaces.

### Conclusion
The lab confirms practical understanding of Creational and Structural GoF patterns, with working implementations proving that Singleton restricts instantiation to one object and Adapter successfully bridges two incompatible interfaces.
