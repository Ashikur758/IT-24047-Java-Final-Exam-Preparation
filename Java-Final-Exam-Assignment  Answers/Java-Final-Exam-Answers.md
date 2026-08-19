# Java Programming — Final Exam Answer Key
### Companion to the "Final Exam Preparation Notebook" (L1–L12)

---

## L1 — Encapsulation and Polymorphism

### 1.1 Encapsulation
Encapsulation is the OOP principle of bundling data (fields) and the methods that operate on that data into a single unit (class), while restricting direct access to the internal state from outside the class.

Java achieves it through:
- **Access modifiers** — fields are declared `private` so they cannot be accessed directly from outside the class.
- **Getter/setter methods** — `public` methods (`getX()`, `setX()`) provide controlled, validated access to the private fields.

**Real-life analogy:** An ATM machine. You can deposit or withdraw money (public methods), but you never touch the bank's internal ledger or vault directly (private data). The machine validates your request (e.g., checks sufficient balance) before allowing the operation.

### 1.2 Polymorphism
Polymorphism means "many forms" — the ability of an object/reference to behave differently depending on context.

| Type | Also called | Resolved | Example |
|---|---|---|---|
| Compile-time | Static, Early Binding | At compile time | Method **overloading** — `add(int,int)` vs `add(double,double)` |
| Run-time | Dynamic, Late Binding | At execution time (via vtable) | Method **overriding** — a `Shape` reference calling `area()` invokes `Circle.area()` or `Rectangle.area()` depending on the actual object |

### 1.3 Practical — BankAccount

```java
public class BankAccount {
    private double balance;

    public BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }

    // Encapsulation: controlled read access
    public double getBalance() {
        return balance;
    }

    // Polymorphism: overloaded deposit methods
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: " + amount + " | New Balance: " + balance);
        }
    }

    public void deposit(double amount, String remarks) {
        deposit(amount); // reuse
        System.out.println("Remarks: " + remarks);
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount acc = new BankAccount(1000.0);
        acc.deposit(500.0);
        acc.deposit(200.0, "Salary Credit");
        System.out.println("Final Balance: " + acc.getBalance());
    }
}
```

---

## L2 — Method Overloading vs Overriding (Early vs Late Binding)

### 2.1 Overloading vs Overriding

| Aspect | Overloading | Overriding |
|---|---|---|
| Definition | Same method name, different parameter list, same class | Same method name & signature, redefined in a subclass |
| Class involved | One class (or same class via inheritance) | Two classes (parent–child) |
| Parameters | Must differ (number/type/order) | Must be identical |
| Return type | Can differ | Must be same or covariant |
| Binding time | Compile time (static) | Run time (dynamic) |

### 2.2 Early vs Late Binding
- **Early (static) binding:** The compiler determines which method to call at compile time, based on the reference type and the method signature. Used for overloading, `static`, `private`, and `final` methods.
- **Late (dynamic) binding:** The JVM determines which method to call at run time, based on the actual object type, not the reference type. This is required for overriding because the actual object (subclass instance) is only known at run time — the JVM uses the object's virtual method table to resolve the call.

### 2.3 Practical — Shape hierarchy

```java
public abstract class Shape {
    public abstract double area(); // overridden -> late binding

    // Overloaded methods -> early binding
    public void describe(String name) {
        System.out.println("Shape: " + name);
    }

    public void describe(String name, int sides) {
        System.out.println("Shape: " + name + ", Sides: " + sides);
    }
}

public class Circle extends Shape {
    private double radius;
    public Circle(double radius) { this.radius = radius; }
    @Override
    public double area() { return Math.PI * radius * radius; }
}

public class Rectangle extends Shape {
    private double length, width;
    public Rectangle(double length, double width) {
        this.length = length; this.width = width;
    }
    @Override
    public double area() { return length * width; }
}

public class Main {
    public static void main(String[] args) {
        Shape s1 = new Circle(5);
        Shape s2 = new Rectangle(4, 6);

        System.out.println("Circle area: " + s1.area());       // late binding
        System.out.println("Rectangle area: " + s2.area());    // late binding

        s1.describe("Circle");            // early binding
        s2.describe("Rectangle", 4);      // early binding
    }
}
```
**Sample Output:**
```
Circle area: 78.53981633974483
Rectangle area: 24.0
Shape: Circle
Shape: Rectangle, Sides: 4
```

---

## L3 — Abstract Class vs Interface

### 3.1 Definitions & Differences
- **Abstract class:** A class declared `abstract` that may contain both abstract (unimplemented) and concrete (implemented) methods. Cannot be instantiated directly.
- **Interface:** A contract declaring method signatures (and, since Java 8, `default`/`static` methods) that implementing classes must fulfil.

| Feature | Abstract Class | Interface |
|---|---|---|
| Fields | Instance fields (any modifier) | Only `public static final` constants |
| Constructors | Can have constructors | Cannot have constructors |
| Method bodies | Can mix abstract + concrete methods | Traditionally none; `default`/`static` allowed since Java 8 |
| Multiple inheritance | A class can extend only ONE abstract class | A class can implement MANY interfaces |

### 3.2 When to choose which
- **Abstract class** — when classes share an "is-a" relationship with common state/behaviour. E.g., `Vehicle` (abstract) provides shared fields like `speed` and a concrete `startEngine()`, while subclasses `Car`, `Bike` differ only in `fuelType()`.
- **Interface** — when unrelated classes share a "can-do" capability, without shared implementation. E.g., `Insurable` can be implemented by both `Car` and `House`, which are otherwise unrelated classes, because both "can be insured."

### 3.3 Practical — Vehicle / Insurable / Car

```java
public abstract class Vehicle {
    protected String model;
    public Vehicle(String model) { this.model = model; }

    // Concrete method shared by all vehicles
    public void startEngine() {
        System.out.println(model + " engine started.");
    }

    // Must be implemented differently by each subtype
    public abstract String fuelType();
}

public interface Insurable {
    double calculatePremium();
}

public class Car extends Vehicle implements Insurable {
    private double value;

    public Car(String model, double value) {
        super(model);
        this.value = value;
    }

    @Override
    public String fuelType() { return "Petrol/Diesel"; }

    @Override
    public double calculatePremium() { return value * 0.03; }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car("Toyota Corolla", 20000);
        car.startEngine();
        System.out.println("Fuel type: " + car.fuelType());
        System.out.println("Premium: " + car.calculatePremium());
    }
}
```
*Comment:* `Vehicle` is abstract because all vehicles share state (`model`) and behaviour (`startEngine()`), fitting an "is-a" hierarchy. `Insurable` is an interface because "being insurable" is a capability that unrelated classes (Car, House, Boat) could also share without any common implementation.

---

## L4 — Collection Framework

### 4.1 ArrayList vs Vector vs LinkedList

| Feature | ArrayList | Vector | LinkedList |
|---|---|---|---|
| Structure | Dynamic (resizable) array | Dynamic array | Doubly linked list |
| Synchronized | No | Yes (all methods synchronized) | No |
| Random access | Fast — O(1) | Fast — O(1) | Slow — O(n) |
| Insert/delete (middle) | Slow — O(n), shifting required | Slow — O(n) | Fast — O(1) once position found |
| Growth | Increases by 50% | Doubles in size | N/A (node-based) |

### 4.2 Set and its implementations
A `Set` is a collection that stores **unique** elements (no duplicates).
- **HashSet** — backed by a hash table; no guaranteed order; O(1) average add/lookup.
- **LinkedHashSet** — hash table + linked list; preserves **insertion order**.
- **TreeSet** — backed by a Red-Black tree (`TreeMap` internally); elements are automatically kept in **sorted (natural or comparator-defined) order**, achieved by inserting each element into its correct position in the tree according to `compareTo()` or a supplied `Comparator`.

### 4.3 Practical — ArrayList vs TreeSet

```java
import java.util.ArrayList;
import java.util.TreeSet;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> nameList = new ArrayList<>();
        nameList.add("Karim");
        nameList.add("Anika");
        nameList.add("Rahim");
        nameList.add("Fahim");
        nameList.add("Bithi");

        System.out.println("ArrayList (insertion order):");
        for (String name : nameList) {
            System.out.println(name);
        }

        TreeSet<String> nameSet = new TreeSet<>(nameList);
        System.out.println("\nTreeSet (sorted order):");
        for (String name : nameSet) {
            System.out.println(name);
        }
    }
}
```
*Comment:* The `ArrayList` prints names in the exact order they were added. The `TreeSet` automatically sorts them alphabetically (Anika, Bithi, Fahim, Karim, Rahim) and removes any duplicates.

---

## L5 — Multithreading & Custom Exception Handling

### 5.1 Ways to implement multithreading
1. **Extending `Thread`** and overriding `run()`.
2. **Implementing `Runnable`** and passing the instance to a `Thread`.
3. **`ExecutorService` with `Callable`/`Runnable`** — a thread-pool-managed, higher-level approach that also supports return values via `Future`.

**Preferred:** Implementing `Runnable` (or using `ExecutorService`) is generally preferred because Java supports only single inheritance — extending `Thread` uses up your one `extends`, whereas implementing `Runnable` leaves the class free to extend another class. `ExecutorService` is preferred in production code for better resource management (thread pooling, reuse).

### 5.2 Practical — Two threads

```java
class ThreadA extends Thread {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("ThreadA (extends Thread): " + i);
        }
    }
}

class ThreadB implements Runnable {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("ThreadB (implements Runnable): " + i);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ThreadA t1 = new ThreadA();
        Thread t2 = new Thread(new ThreadB());

        t1.start();
        t2.start();
    }
}
```

### 5.3 Practical — Custom Exception

```java
// Custom checked exception
class InvalidRadiusException extends Exception {
    public InvalidRadiusException(String message) {
        super(message);
    }
}

class Circle {
    private double radius;

    public Circle(double radius) throws InvalidRadiusException {
        if (radius < 0) {
            throw new InvalidRadiusException("Radius cannot be negative: " + radius);
        }
        this.radius = radius;
    }

    public double area() {
        return Math.PI * radius * radius;
    }
}

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter radius: ");
        double r = sc.nextDouble();

        try {
            Circle c = new Circle(r);
            System.out.println("Area: " + c.area());
        } catch (InvalidRadiusException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

---

## L6 — JDBC with MySQL/Oracle (MVC Pattern)

### 6.1 JDBC connection steps
1. **Load the driver** (auto-registered via JDBC 4.0+ Service Provider, or `Class.forName("com.mysql.cj.jdbc.Driver")`).
2. **Establish connection** — `Connection con = DriverManager.getConnection(url, user, password);`
3. **Create a statement** — `PreparedStatement ps = con.prepareStatement(sql);`
4. **Execute the query** — `ps.executeUpdate()` (insert/update/delete) or `ps.executeQuery()` (select, returns `ResultSet`).
5. **Process the `ResultSet`** (if any) and **close resources** (`con`, `ps`, `rs`) — ideally with try-with-resources.

**Key classes:** `DriverManager` (obtains connections), `Connection` (session with DB), `PreparedStatement` (precompiled, parameterized SQL — prevents SQL injection), `ResultSet` (tabular query results).

### 6.2 MVC Pattern
**MVC (Model-View-Controller)** separates an application into three layers:
- **Model** — represents data/business objects (e.g., `Student` class with fields).
- **View** — presentation layer that displays data to the user (console output, JSP, JavaFX UI).
- **Controller** — mediates between Model and View; handles input and business logic (e.g., a DAO class that talks to the database).

In a JDBC app: the POJO class (`Student`) = Model, the DAO class (`StudentDAO`) using JDBC = Controller, and the class collecting input / printing results (`Main`) = View.

### 6.3 Practical — MVC + JDBC

```java
// ---------- Model ----------
public class Student {
    private int id;
    private String name;
    private double cgpa;

    public Student(int id, String name, double cgpa) {
        this.id = id; this.name = name; this.cgpa = cgpa;
    }
    public int getId() { return id; }
    public String getName() { return name; }
    public double getCgpa() { return cgpa; }
}

// ---------- Controller / DAO ----------
import java.sql.*;

public class StudentDAO {
    private static final String URL = "jdbc:mysql://localhost:3306/student_db";
    private static final String USER = "root";
    private static final String PASS = "password";

    public void insert(Student s) {
        String sql = "INSERT INTO Students (id, name, cgpa) VALUES (?, ?, ?)";
        try (Connection con = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setInt(1, s.getId());
            ps.setString(2, s.getName());
            ps.setDouble(3, s.getCgpa());
            ps.executeUpdate();
            System.out.println("Student inserted successfully.");
        } catch (SQLException e) {
            System.out.println("DB Error: " + e.getMessage());
        }
    }
}

// ---------- View ----------
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("ID: ");
        int id = sc.nextInt();
        System.out.print("Name: ");
        String name = sc.next();
        System.out.print("CGPA: ");
        double cgpa = sc.nextDouble();

        Student student = new Student(id, name, cgpa);
        StudentDAO dao = new StudentDAO();
        dao.insert(student);
    }
}
```

---

## L7 — JavaFX — House Loan Calculator

### 7.1 JavaFX application structure
- **`Application`** — the base class every JavaFX app extends; the JVM calls its `launch()`/`start()` lifecycle.
- **`Stage`** — the top-level window (like a `JFrame`).
- **`Scene`** — the container for all content displayed inside a `Stage`; holds the root layout node.
- **`GridPane` / `VBox`** — layout panes that arrange child nodes (`GridPane` in rows/columns; `VBox` vertically).

**Role of `start()`:** It's the main entry point of a JavaFX application (called automatically after `launch()`), where the UI is built: the scene graph is constructed, the `Scene` is attached to the `Stage`, and `stage.show()` makes the window visible.

### 7.2 Practical — GridPane layout

```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class LoanCalculator extends Application {
    TextField loanField = new TextField();
    TextField rateField = new TextField();
    TextField yearsField = new TextField();
    Label resultLabel = new Label();
    Label totalLabel = new Label();
    Label diffLabel = new Label();

    @Override
    public void start(Stage stage) {
        GridPane grid = new GridPane();
        grid.setPadding(new Insets(15));
        grid.setHgap(10);
        grid.setVgap(10);

        grid.add(new Label("Loan Amount:"), 0, 0);
        grid.add(loanField, 1, 0);
        grid.add(new Label("Annual Rate (%):"), 0, 1);
        grid.add(rateField, 1, 1);
        grid.add(new Label("Number of Years:"), 0, 2);
        grid.add(yearsField, 1, 2);

        Button calcBtn = new Button("Calculate");
        grid.add(calcBtn, 1, 3);

        grid.add(new Label("Monthly Installment:"), 0, 4);
        grid.add(resultLabel, 1, 4);
        grid.add(new Label("Total Payment:"), 0, 5);
        grid.add(totalLabel, 1, 5);
        grid.add(new Label("Difference:"), 0, 6);
        grid.add(diffLabel, 1, 6);

        calcBtn.setOnAction(e -> calculate());

        stage.setScene(new Scene(grid, 350, 300));
        stage.setTitle("House Loan Calculator");
        stage.show();
    }

    private void calculate() {
        double loan = Double.parseDouble(loanField.getText());
        double annualRate = Double.parseDouble(rateField.getText());
        int years = Integer.parseInt(yearsField.getText());

        double monthlyRate = (annualRate / 100) / 12;
        int months = years * 12;

        double monthlyPayment = (loan * monthlyRate)
                / (1 - Math.pow(1 + monthlyRate, -months));

        double totalPayment = monthlyPayment * months;
        double difference = totalPayment - loan;

        resultLabel.setText(String.format("%.2f", monthlyPayment));
        totalLabel.setText(String.format("%.2f", totalPayment));
        diffLabel.setText(String.format("%.2f", difference));
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

### 7.3 Event handler explanation
The `calculate()` method (bound via `calcBtn.setOnAction(e -> calculate())`) reads the three text fields, applies the standard **amortization formula**:

```
M = P × r / (1 − (1 + r)^−n)
```
where `P` = loan amount, `r` = monthly interest rate (`annualRate/100/12`), `n` = number of monthly payments (`years × 12`). It then computes `Total Payment = M × n` and `Difference = Total Payment − Loan Amount`, displaying all three in the result labels.

---

## L8 — Socket Programming & Java RMI (Chat System)

### 8.1 Socket vs RMI

| Aspect | Socket Programming | Java RMI |
|---|---|---|
| Level | Low-level, raw byte/character streams | High-level, object-oriented method calls |
| What is exchanged | Raw data (text/bytes) you must parse | Remote method invocations with real Java objects |
| Complexity | You implement the protocol yourself | Framework handles marshalling/network details |
| Use case | Cross-language communication, custom protocols, chat apps | Pure Java-to-Java distributed applications where you want remote objects to behave like local ones |

**When to prefer:** Use **sockets** when you need fine control, cross-platform/cross-language interoperability, or a lightweight custom protocol (e.g., a simple chat client-server). Use **RMI** when both ends are Java and you want to invoke methods on remote objects transparently, without manually designing a message protocol.

### 8.2 Practical — Server

```java
import java.io.*;
import java.net.*;

public class ChatServer {
    public static void main(String[] args) throws IOException {
        ServerSocket serverSocket = new ServerSocket(5000);
        System.out.println("Server started, waiting for client...");

        Socket clientSocket = serverSocket.accept();
        System.out.println("Client connected.");

        BufferedReader in = new BufferedReader(
                new InputStreamReader(clientSocket.getInputStream()));
        PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);

        String message = in.readLine();
        System.out.println("Client says: " + message);

        out.println("Server received: " + message);

        clientSocket.close();
        serverSocket.close();
    }
}
```

### 8.3 Practical — Client

```java
import java.io.*;
import java.net.*;
import java.util.Scanner;

public class ChatClient {
    public static void main(String[] args) throws IOException {
        Socket socket = new Socket("localhost", 5000);

        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
        BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream()));

        Scanner sc = new Scanner(System.in);
        System.out.print("Enter message: ");
        String message = sc.nextLine();

        out.println(message);

        String reply = in.readLine();
        System.out.println("Server replied: " + reply);

        socket.close();
    }
}
```

---

## L9 — Servlet + JSP + JDBC CRUD (Student Records)

### 9.1 Project setup steps
1. **Create the database:** `CREATE DATABASE student_db;` then a `Students` table: `id INT PRIMARY KEY, name VARCHAR(50), cgpa DOUBLE`.
2. **Set up a Dynamic Web Project** in the IDE (Eclipse/NetBeans) with a `web.xml` or annotation-based servlet mapping (`@WebServlet("/addStudent")`).
3. **Add the JDBC driver** (MySQL Connector/J) to the project's `lib`/classpath.
4. **Configure the connection string:** `jdbc:mysql://localhost:3306/student_db` with the appropriate username/password.
5. **Map form fields to servlet parameters** (`request.getParameter("name")`, etc.) and forward/redirect to a JSP for the response view.

### 9.2 Practical — Servlet doPost()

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

### 9.3 Practical — JSP display page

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

---

## L10 — Spring Boot REST API with JPA/ORM

### 10.1 Setup steps
1. **Create a Spring Boot project** (via Spring Initializr) with dependencies: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, and the MySQL connector (`mysql-connector-j`).
2. **Configure `application.properties`** with the datasource URL, username, password, and `spring.jpa.hibernate.ddl-auto=update`.
3. **Define an `@Entity`** class mapped to a table.
4. **Create a `Repository` interface** extending `JpaRepository`.
5. **Create a `@RestController`** exposing REST endpoints that use the repository.

**Role of embedded Tomcat:** Spring Boot bundles an embedded Tomcat server inside the application (via `spring-boot-starter-web`), so the app runs as a self-contained executable JAR (`java -jar app.jar`) with no need to separately install/deploy to an external servlet container.

### 10.2 Practical — Entity + Repository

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

    // getters and setters
    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getCgpa() { return cgpa; }
    public void setCgpa(double cgpa) { this.cgpa = cgpa; }
}
```

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

### 10.3 Practical — REST Controller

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

---

## L11 — Servlet CRUD — District Quiz Game

### 11.1 Database schema design

```sql
CREATE DATABASE quiz_db;

CREATE TABLE Questions (
    q_id INT PRIMARY KEY AUTO_INCREMENT,
    category VARCHAR(30),       -- 'Crops', 'Geography', 'Institution'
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
**Justification:** `Questions` is normalized by `category` so each of the three topic types (crops/geography/institutions) can be filtered independently; storing options as separate columns keeps retrieval simple for a fixed-choice MCQ UI. `PlayerScore` is a separate table because a player's cumulative result is a different entity from the question bank, and `played_on` supports leaderboard/history features.

### 11.2 Practical — Save Score Servlet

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

### 11.3 Practical — Quiz logic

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

---

## L12 — GoF Design Patterns

### 12.1 The 5 Creational Patterns
1. **Singleton** — Ensures a class has only one instance and provides a global point of access to it.
2. **Factory Method** — Defines an interface for creating an object, letting subclasses decide which class to instantiate.
3. **Abstract Factory** — Provides an interface for creating families of related objects without specifying their concrete classes.
4. **Builder** — Separates the construction of a complex object from its representation, allowing step-by-step construction.
5. **Prototype** — Creates new objects by copying (cloning) an existing object instead of instantiating from scratch.

### 12.2 The 7 Structural Patterns
1. **Adapter** — Converts the interface of a class into another interface clients expect, letting incompatible interfaces work together.
2. **Bridge** — Decouples an abstraction from its implementation so the two can vary independently.
3. **Composite** — Composes objects into tree structures to represent part-whole hierarchies, letting clients treat individual objects and compositions uniformly.
4. **Decorator** — Attaches additional responsibilities to an object dynamically, as a flexible alternative to subclassing.
5. **Facade** — Provides a simplified, unified interface to a complex subsystem.
6. **Flyweight** — Uses sharing to support large numbers of fine-grained objects efficiently, minimizing memory usage.
7. **Proxy** — Provides a surrogate/placeholder for another object to control access to it.

### 12.3 Practical — Singleton (thread-safe) & Adapter

**Singleton (thread-safe using double-checked locking):**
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
        s2.showMessage(); // same hash code -> same instance
    }
}
```

**Adapter (converting a `EuropeanSocket` interface to a `USPlug` client expects):**
```java
// Target interface the client expects
interface USPlug {
    String plugIn();
}

// Existing incompatible class
class EuropeanSocket {
    public String connect() {
        return "Connected via European 230V socket";
    }
}

// Adapter bridges EuropeanSocket to USPlug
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

---

## ✅ Pushing to GitHub
```bash
git init
git add Java-Final-Exam-Answers.md
git commit -m "Add complete Java final exam answer key (L1-L12)"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```
