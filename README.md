
# LAB 7 – Exercise 2: Entity & Repository Layers (Spring Boot & JPA)


# Product Management System

## Student Information

- **Name:** Hoàng Xuân Dũng
- **Student ID:** ITITWE22009
- **Class:** Web App Lab 

## Technologies Used

- Spring Boot 3.3.x
- Spring Data JPA
- MySQL 8.0
- Thymeleaf
- Maven

## Setup Instructions

1. Import project into VS Code
2. Create database: `product_management`
3. Update `application.properties` with your MySQL credentials
4. Run: `mvn spring-boot:run`
5. Open browser: http://localhost:8081/products

## Completed Features

- [x] CRUD operations
- [x] Search functionality
- [x] Advanced search with filters
- [x] Validation
- [x] Sorting
- [x] Pagination
- [ ] REST API (Bonus)

## Project Structure

```
entity/ - JPA entities
repository/ - Data access layer
service/ - Business logic layer
controller/ - Web controllers
templates/ - Thymeleaf views
```

## Database Schema

See `schema.sql` for database structure.

## Known Issues

- [List any bugs or limitations]

## Time Spent

Approximately [X] hours

## Screenshots

See `screenshots/` folder.


## 1. Introduction

This README documents **Exercise 2 – Entity & Repository Layers** in the _Spring Boot & JPA CRUD_ lab.

In this exercise, we:

- Design and map the **`products`** table in MySQL.
- Implement the **`Product` entity** using JPA annotations.
- Implement the **`ProductRepository`** using Spring Data JPA.
- Add a **temporary test using `CommandLineRunner`** to verify that the repository can correctly interact with the database.
- Verify the results through **console output** and (optionally) screenshots.

> 💡 This exercise is focused on the **data layer** only. There is no UI or REST controller yet. All verification is done through **database inspection** and **application logs**.

---

## 2. Environment & Prerequisites

- **Java**: 17 (or compatible with your Spring Boot version)
- **Spring Boot**: (as defined in `pom.xml`)
- **Dependencies** (Maven):
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter`
  - `mysql-connector-j`
- **Database**: MySQL
- **IDE**: IntelliJ IDEA / Eclipse / VS Code (any is fine)

> 📸 _Screenshot suggestion:_  
> Take a screenshot of your **IntelliJ project structure**, highlighting:
> - `entity` package
> - `repository` package
> - `ProductManagementApplication` class

---

## 3. Database Design

### 3.1. Database & Table Creation

The MySQL database for this lab is:

```sql
CREATE DATABASE product_management;
USE product_management;

CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT DEFAULT 0,
    category VARCHAR(50),
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3.2. Sample Data

Sample products:

```sql
INSERT INTO products (product_code, name, price, quantity, category, description) VALUES
('P001', 'Laptop Dell XPS 13', 1299.99, 10, 'Electronics', 'High-performance laptop with Intel i7'),
('P002', 'iPhone 15 Pro', 999.99, 25, 'Electronics', 'Latest iPhone with A17 Pro chip'),
('P003', 'Samsung Galaxy S24', 899.99, 20, 'Electronics', 'Flagship Android smartphone'),
('P004', 'Office Chair Ergonomic', 199.99, 50, 'Furniture', 'Comfortable office chair with lumbar support'),
('P005', 'Standing Desk', 399.99, 15, 'Furniture', 'Adjustable height standing desk');
```

This results in:

- Total products: **5**
- Category `"Electronics"`: **3**
- Category `"Furniture"`: **2**

> showing:
>   - `product_management` database
>   - `products` table definition
>   - A `SELECT * FROM products;` query result with 5 rows.

---

## 4. Product Entity (Task 2.1)

### 4.1. File Location

```text
src/main/java/com/example/productmanagement/entity/Product.java
```

### 4.2. Design Goals

The `Product` entity must:

- Be mapped to the `products` table.
- Use appropriate Java types:
  - `BigDecimal` for `price`
  - `LocalDateTime` for `createdAt`
- Include:
  - JPA annotations
  - No-arg and parameterized constructors
  - Getters & setters for all fields
  - A lifecycle callback using `@PrePersist` to initialize `createdAt`
  - A readable `toString()` for debugging

### 4.3. Field Mapping Summary

| Database Column | Java Field   | Type             | Notes                                      |
|-----------------|--------------|------------------|--------------------------------------------|
| `id`            | `id`         | `Long`           | `@Id`, `@GeneratedValue(IDENTITY)`         |
| `product_code`  | `productCode`| `String`         | `@Column(unique = true, nullable = false)` |
| `name`          | `name`       | `String`         | `@Column(nullable = false)`                |
| `price`         | `price`      | `BigDecimal`     | `@Column(precision = 10, scale = 2)`       |
| `quantity`      | `quantity`   | `Integer`        | Normal integer field                       |
| `category`      | `category`   | `String`         | Normal string field                        |
| `description`   | `description`| `String`         | `@Column(columnDefinition = "TEXT")`       |
| `created_at`    | `createdAt`  | `LocalDateTime`  | `@Column(updatable = false)` + `@PrePersist`|

### 4.4. Lifecycle Callback

To automatically set `createdAt` when a row is first inserted, we use:

```java
@PrePersist
public void prePersist() {
    this.createdAt = LocalDateTime.now();
}
```

This ensures:

- `createdAt` is set **once**, before the entity is persisted.
- We do not have to manually set this field in code.

---

## 5. Product Repository (Task 2.2)

### 5.1. File Location

```text
src/main/java/com/example/productmanagement/repository/ProductRepository.java
```

### 5.2. Responsibilities

- Provide access to `Product` objects stored in the `products` table.
- Extend `JpaRepository<Product, Long>` to inherit:
  - `save()`, `findById()`, `findAll()`, `deleteById()`, `count()`, etc.
- Define additional custom finder methods using Spring Data JPA naming conventions.

### 5.3. Repository Interface Design

Key requirements:

- Annotate with `@Repository`.
- Extend `JpaRepository<Product, Long>`.
- Add custom methods:
  - `findByCategory(String category)`
  - `findByNameContaining(String keyword)`
  - `existsByProductCode(String productCode)`

These method names allow Spring Data JPA to **automatically generate SQL queries** based on the method signature.

> 📘 **Examples of how Spring Data JPA interprets method names:**
> - `findByCategory("Electronics")` → `SELECT * FROM products WHERE category = 'Electronics';`
> - `findByNameContaining("Desk")` → `SELECT * FROM products WHERE name LIKE '%Desk%';`
> - `existsByProductCode("P001")` → `SELECT CASE WHEN COUNT(*) > 0 THEN TRUE ELSE FALSE END FROM products WHERE product_code = 'P001';`

---

## 6. CommandLineRunner Test (Task 2.3)

### 6.1. File Location

```text
src/main/java/com/example/productmanagement/ProductManagementApplication.java
```

### 6.2. Purpose

Because at this stage we **do not have a controller or UI**, we use a `CommandLineRunner` to:

- Automatically run some repository queries on application startup.
- Print the results to the console.
- Verify that:
  - Entity mapping is correct.
  - Repository methods work as expected.
  - Database connection is correct.

### 6.3. Expected Test Logic

Typical `CommandLineRunner`:

```java
@SpringBootApplication
public class ProductManagementApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProductManagementApplication.class, args);
    }

    // Temporary test - remove after verification
    @Bean
    CommandLineRunner test(ProductRepository repository) {
        return args -> {
            System.out.println("=== Testing Repository ===");

            // Count all products
            long count = repository.count();
            System.out.println("Total products: " + count);

            // Find all products
            List<Product> products = repository.findAll();
            products.forEach(System.out::println);

            // Find by category
            List<Product> electronics = repository.findByCategory("Electronics");
            System.out.println("\nElectronics: " + electronics.size());

            System.out.println("=== Test Complete ===");
        };
    }
}
```

> 📌 Note: This bean is **temporary** and should be removed or commented out after verifying the repository.

---

## 7. Running & Verifying Exercise 2

### 7.1. Steps to Run

1. Ensure MySQL is running.
2. Create the `product_management` database and `products` table using the SQL script above.
3. Verify that the application `application.properties` points to:
   - Correct database URL
   - Correct username/password
4. Build and run the Spring Boot application from your IDE or via:

   ```bash
   mvn spring-boot:run
   ```

### 7.2. Expected Console Output

If everything is configured correctly, you should see something similar to:

```text
=== Testing Repository ===
Total products: 5
Product{id=1, productCode='P001', name='Laptop Dell XPS 13', price=1299.99, quantity=10, category='Electronics', description='High-performance laptop with Intel i7', createdAt=...}
Product{id=2, productCode='P002', name='iPhone 15 Pro', price=999.99, quantity=25, category='Electronics', description='Latest iPhone with A17 Pro chip', createdAt=...}
Product{id=3, productCode='P003', name='Samsung Galaxy S24', price=899.99, quantity=20, category='Electronics', description='Flagship Android smartphone', createdAt=...}
Product{id=4, productCode='P004', name='Office Chair Ergonomic', price=199.99, quantity=50, category='Furniture', description='Comfortable office chair with lumbar support', createdAt=...}
Product{id=5, productCode='P005', name='Standing Desk', price=399.99, quantity=15, category='Furniture', description='Adjustable height standing desk', createdAt=...}

Electronics: 3
=== Test Complete ===
```

Key points to observe:

- `Total products: 5` → matches the number of rows in the database.
- Five `Product` objects are printed, matching the sample data.
- `Electronics: 3` → there are three Electronics products in the sample data.

> 📸

> ![images](images/ex2.png)

> - Screenshot of the **console output** showing:
>   - The `=== Testing Repository ===` header
>   - Total product count
>   - Printed product list
>   - `Electronics: 3`
>   - `=== Test Complete ===` footer

---

## 8. Workflow Overview

### 8.1. Logical Workflow

```text
MySQL (products table)
        ↑
        │   JPA/Hibernate
        │
Product Entity  <-->  ProductRepository  <-->  CommandLineRunner (in main application)
```

Step-by-step:

1. The application starts and Spring Boot initializes:
   - JPA/Hibernate
   - Entity scanning
   - Repositories
2. `CommandLineRunner` runs after the context is fully initialized.
3. `ProductRepository` queries the database:
   - `count()`
   - `findAll()`
   - `findByCategory("Electronics")`
4. Results are printed to the console.
5. We manually verify that the output matches the expected data from MySQL.

---

## 9. Common Issues & Debugging Tips

### 9.1. Application fails to start (DB error)

- Check `spring.datasource.url`, `username`, `password`.
- Make sure MySQL server is running.
- Ensure the `product_management` database exists.

### 9.2. `Table 'product_management.products' doesn't exist`

- Verify the `CREATE TABLE` script has been executed.
- Check that the `spring.jpa.hibernate.ddl-auto` setting is correct (`none`, `update`, etc.).

### 9.3. `NullPointerException` in `CommandLineRunner`

- Ensure `ProductRepository` is correctly annotated with `@Repository`.
- Ensure `Product` is in a package scanned by Spring Boot (same or sub-package of main class).

### 9.4. `Electronics: 0` even though data exists

- Check `category` values in database:
  - Must be exactly `"Electronics"` (case-sensitive in many DBs).
- Confirm `findByCategory("Electronics")` is using the correct string.

---

## 11. Conclusion

Exercise 2 lays the **foundation** for the rest of the lab:

- We verified that the entity and repository layers are working correctly.
- We confirmed that Spring Boot can connect to MySQL and retrieve real data.
- This exercise ensures that future features (controllers, views, REST APIs, validation, etc.) will be built on top of a **solid and tested data layer**.

At this point, you should be confident that:

- Your JPA mapping is correct.
- Your repository methods are functioning.
- Your application is correctly integrated with the MySQL database.

# LAB 7 – EXERCISE 3: SERVICE LAYER (REPORT)

This report documents **Exercise 3**, covering the SERVICE LAYER implementation for the Spring Boot & JPA CRUD project.

---

## ✅ 1. Objective

Exercise 3 focuses on:

- Creating the `ProductService` interface  
- Implementing the `ProductServiceImpl` service class  
- Applying business logic and transactional behavior  
- Connecting service → repository → database  
- Testing service operations through console output  

This layer sits between **Controller** and **Repository**, ensuring clean separation of responsibilities.

---

## 📁 2. Relevant Project Structure

```
src/main/java/com/example/productmanagement/
│
├── service/
│   ├── ProductService.java
│   └── ProductServiceImpl.java
│
└── repository/
    └── ProductRepository.java
```

You may include a screenshot showing this folder tree in IntelliJ.

---

## 📘 3. ProductService Interface (Task 3.1)

**File:** `ProductService.java`

The interface defines 6 core operations:

- `List<Product> getAllProducts()`  
- `Optional<Product> getProductById(Long id)`  
- `Product saveProduct(Product product)`  
- `void deleteProduct(Long id)`  
- `List<Product> searchProducts(String keyword)`  
- `List<Product> getProductsByCategory(String category)`

These methods abstract the business logic and prevent controllers from depending on repositories.

**Screenshot suggestion:**  
*Open ProductService.java and capture the interface declarations.*

---

## 🧠 4. ProductServiceImpl Implementation (Task 3.2)

**File:** `ProductServiceImpl.java`

### 🔹 Important Annotations

| Annotation | Purpose |
|-----------|----------|
| `@Service` | Marks this class as a Spring-managed service bean |
| `@Transactional` | Ensures all service operations run within transactions |

### 🔹 Dependency Injection (Constructor Injection)

Constructor injection ensures:

- Immutability  
- Better unit testing  
- Clear dependency requirements  

### 🔹 Method Implementations Overview

| Method | Logic |
|--------|-------|
| `getAllProducts()` | Returns all products (`findAll()`) |
| `getProductById(id)` | Wraps `findById()` |
| `saveProduct(product)` | Saves new/updated product |
| `deleteProduct(id)` | Deletes by ID |
| `searchProducts(keyword)` | Calls `findByNameContaining(keyword)` |
| `getProductsByCategory(category)` | Calls `findByCategory(category)` |

---

## 🔗 5. Relationship Between Service, Repository & Database

```
Controller  →  ProductService  →  ProductRepository  →  Database
```

The service layer:

- Delegates database operations to repository  
- Adds optional business rules (e.g., keyword empty → return all products)  
- Ensures consistent and clean communication between layers  

---

## 🧪 6. Testing the Service Layer (Checkpoint #3)

You can test EX3 using a **temporary CommandLineRunner**:

```java
@Bean
CommandLineRunner testService(ProductService service) {
    return args -> {
        System.out.println("=== SERVICE TEST ===");

        System.out.println(service.getAllProducts());
        System.out.println(service.searchProducts("iPhone"));
        System.out.println(service.getProductsByCategory("Electronics"));

        System.out.println("=== TEST COMPLETE ===");
    };
}
```

Run the application → Check console.

---

## 📸 

![ex](images/ex3.png)

```
=== SERVICE TEST ===
[List of all products ...]
[List of searched products ...]
[List of products in category Electronics ...]
=== TEST COMPLETE ===
```

💡 This proves:
- Service calls work  
- Repository integration works  
- Database communication is correct  

---

# LAB 7 – EXERCISE 4: CONTROLLER & VIEWS (REPORT)

## 1. Exercise Overview

Exercise 4 connects the previously implemented **Entity**, **Repository**, and **Service** layers with a complete **web interface** using Spring MVC and Thymeleaf.

Scope of this exercise:

- Implement the **`ProductController`** to handle all HTTP requests related to products.
- Build the **product list view** (`product-list.html`) to display and search products.
- Build the **product form view** (`product-form.html`) to add and edit products.
- Demonstrate full **CRUD operations** through the browser.

This report describes the code structure, request mappings, view behavior, and how each requirement of Exercise 4 is satisfied.

---

## 2. Files Implemented in Exercise 4

- `src/main/java/com/example/productmanagement/controller/ProductController.java`
- `src/main/resources/templates/product-list.html`
- `src/main/resources/templates/product-form.html`

These files complete the **Controller & View** part of the MVC architecture:

```text
Controller (ProductController)
      ↓
Service (ProductService)
      ↓
Repository (ProductRepository)
      ↓
Database (MySQL – products table)
```

---

## 3. ProductController (Task 4.1)

**File:** `ProductController.java`

### 3.1. Source Code

```java
package com.example.product_management.controller;

import com.example.product_management.entity.Product;
import com.example.product_management.service.ProductService;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;
import jakarta.validation.Valid;
import org.springframework.validation.BindingResult;
import org.springframework.data.domain.Sort;

import java.math.BigDecimal;
import java.util.List;

@Controller
@RequestMapping("/products")
public class ProductController {
    
    private final ProductService productService;
    
    public ProductController(ProductService productService) {
        this.productService = productService;
    }
    
    // List all products
    @GetMapping
    public String listProducts(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String category,
            @RequestParam(required = false) BigDecimal minPrice,
            @RequestParam(required = false) BigDecimal maxPrice,
            @RequestParam(required = false) String sortBy,
            @RequestParam(defaultValue = "asc") String sortDir,
            Model model) {

        if (name != null && name.trim().isEmpty()) name = null;
        if (category != null && category.trim().isEmpty()) category = null;

        Sort sort = Sort.unsorted();
        if (sortBy != null && !sortBy.isEmpty()) {
            sort = sortDir.equals("asc") ? Sort.by(sortBy).ascending() : Sort.by(sortBy).descending();
        }

        List<Product> products = productService.searchProductsAdvanced(name, category, minPrice, maxPrice, sort);

        model.addAttribute("products", products);
        
        model.addAttribute("searchName", name);
        model.addAttribute("searchCategory", category);
        model.addAttribute("searchMinPrice", minPrice);
        model.addAttribute("searchMaxPrice", maxPrice);
        model.addAttribute("sortBy", sortBy);
        model.addAttribute("sortDir", sortDir);

        return "product-list";
    }
    
    // Show form for new product
    @GetMapping("/new")
    public String showNewForm(Model model) {
        Product product = new Product();
        model.addAttribute("product", product);
        return "product-form";
    }
    
    // Show form for editing product
    @GetMapping("/edit/{id}")
    public String showEditForm(@PathVariable Long id, Model model, RedirectAttributes redirectAttributes) {
        return productService.getProductById(id)
                .map(product -> {
                    model.addAttribute("product", product);
                    return "product-form";
                })
                .orElseGet(() -> {
                    redirectAttributes.addFlashAttribute("error", "Product not found");
                    return "redirect:/products";
                });
    }
    
    // Save product (create or update)
    @PostMapping("/save")
    public String saveProduct(
        @Valid @ModelAttribute("product") Product product,
        BindingResult result,
        Model model,
        RedirectAttributes redirectAttributes) {
        
        if (result.hasErrors()) {
            return "product-form";
        }
        
        try {
            productService.saveProduct(product);
            redirectAttributes.addFlashAttribute("message", "Product saved successfully!");
        } catch (Exception e) {
            redirectAttributes.addFlashAttribute("error", "Error: " + e.getMessage());
        }
        
        return "redirect:/products";
    }
    
    // Delete product
    @GetMapping("/delete/{id}")
    public String deleteProduct(@PathVariable Long id, RedirectAttributes redirectAttributes) {
        try {
            productService.deleteProduct(id);
            redirectAttributes.addFlashAttribute("message", "Product deleted successfully!");
        } catch (Exception e) {
            redirectAttributes.addFlashAttribute("error", "Error deleting product: " + e.getMessage());
        }
        return "redirect:/products";
    }
    
    // Search products
    @GetMapping("/search")
    public String searchProducts(
        @RequestParam("keyword") String keyword,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "5") int size, // Default to 5 items per page
        Model model) {
        
        Pageable pageable = PageRequest.of(page, size);
        Page<Product> productPage = productService.searchProducts(keyword, pageable);
        
        model.addAttribute("products", productPage.getContent());
        model.addAttribute("currentPage", page);
        model.addAttribute("totalPages", productPage.getTotalPages());
        model.addAttribute("keyword", keyword); // Crucial for keeping the search term in pagination links
        
        return "product-list";
    }

    @ModelAttribute("categories")
    public List<String> populateCategories() {
        return productService.getAllCategories();
    }
}

```

### 3.2. Class-Level Configuration

- The class is annotated with `@Controller`  
  → Marks this class as a Spring MVC controller so Spring can detect and register it.

- The class is annotated with `@RequestMapping("/products")`  
  → All handler methods in this controller are mapped under the base path `/products`.

- A `ProductService` is injected via **constructor injection** (with `@Autowired` on the constructor or implicit in newer Spring versions).  
  This allows the controller to delegate all business logic and persistence operations to the service layer.

### 3.3. Handler Methods

This controller implements all required endpoints for listing, creating, editing, saving, deleting, and searching products. Each method returns a **view name** or a **redirect**.

#### 3.3.1. List All Products – `GET /products`

- Annotation: `@GetMapping`
- URL: `/products`
- Parameters: `Model model`
- Steps:
  1. Calls `productService.getAllProducts()` to retrieve the full list of products.
  2. Places the list into the model with key `"products"`.
  3. Returns view name `"product-list"`.

Effect in UI:
- Displays all products in a table on the main page.

This method satisfies the requirement **“List all products – GET /products”** and contributes to the evaluation criteria for **list products**.

#### 3.3.2. Show New Product Form – `GET /products/new`

- Annotation: `@GetMapping("/new")`
- URL: `/products/new`
- Parameters: `Model model`
- Steps:
  1. Creates a new, empty `Product` instance.
  2. Adds it to the model with key `"product"`.
  3. Returns `"product-form"`.

Effect in UI:
- Opens the form view in **“Add New Product”** mode.  
- Because `product.id` is `null`, the form title displays the “Add” label.

This method satisfies the requirement **“Show new product form – GET /products/new”**.

#### 3.3.3. Show Edit Form – `GET /products/edit/<built-in function id>`

- Annotation: `@GetMapping("/edit/<built-in function id>")`
- URL: `/products/edit/<built-in function id>`
- Parameters: `@PathVariable Long id`, `Model model`, `RedirectAttributes redirectAttributes`
- Steps:
  1. Calls `productService.getProductById(id)` which returns an `Optional<Product>`.
  2. If the product exists:
     - Adds it into the model as `"product"`.
     - Returns `"product-form"` to reuse the same form view in edit mode.
  3. If the product does not exist:
     - Adds a flash error message (e.g. `"Product not found"`).
     - Redirects to `"redirect:/products"`.

Effect in UI:
- When clicking **Edit** on the list page, the form is pre-filled with existing product data.
- If the product no longer exists, the user is safely redirected with an error message.

This method implements the hint from the exercise using `Optional.map(...).orElseGet(...)` pattern.

#### 3.3.4. Save Product – `POST /products/save`

- Annotation: `@PostMapping("/save")`
- URL: `/products/save`
- Parameters: `@ModelAttribute("product") Product product`, `RedirectAttributes redirectAttributes`
- Steps:
  1. Calls `productService.saveProduct(product)` to either create a new product or update an existing one.
  2. Adds a success flash message (e.g. `"Product saved successfully"`).
  3. Returns `"redirect:/products"`.

Effect in UI:
- Handles both **add** and **edit** submits from the same form.
- After saving, the user is redirected back to the list page where the updated data is shown and the success message is displayed.

This method satisfies the **save functionality** requirement.

#### 3.3.5. Delete Product – `GET /products/delete/<built-in function id>`

- Annotation: `@GetMapping("/delete/<built-in function id>")`
- URL: `/products/delete/<built-in function id>`
- Parameters: `@PathVariable Long id`, `RedirectAttributes redirectAttributes`
- Steps:
  1. Calls `productService.deleteProduct(id)`.
  2. Adds a flash success message (e.g. `"Product deleted successfully"`).
  3. Returns `"redirect:/products"`.

Effect in UI:
- When the user clicks **Delete** on the list view, the product is removed from the database and the page is refreshed with a confirmation message.

This method satisfies the **delete functionality** requirement.

#### 3.3.6. Search Products – `GET /products/search`

- Annotation: `@GetMapping("/search")`
- URL: `/products/search`
- Parameters: `@RequestParam("keyword") String keyword`, `Model model`
- Steps:
  1. Calls `productService.searchProducts(keyword)`.
  2. Adds the resulting list to the model as `"products"`.
  3. Adds the current keyword to the model as `"keyword"`.
  4. Returns `"product-list"` to reuse the same list view for search results.

Effect in UI:
- The user can search products by a keyword in the name.
- The results are displayed in the same table, filtered by the search term.

This method satisfies the requirement **“Search products – GET /products/search”**.

---

## 4. Product List View – `product-list.html` (Task 4.2)

**File:** `src/main/resources/templates/product-list.html`

### 4.1. Source Code

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Product Management</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        padding: 20px;
      }

      .container {
        max-width: 1200px;
        margin: 0 auto;
        background: white;
        border-radius: 10px;
        padding: 30px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      }

      h1 {
        color: #667eea;
        margin-bottom: 20px;
        text-align: center;
      }

      .alert {
        padding: 15px;
        margin-bottom: 20px;
        border-radius: 5px;
      }

      .alert-success {
        background-color: #d4edda;
        color: #155724;
        border: 1px solid #c3e6cb;
      }

      .alert-error {
        background-color: #f8d7da;
        color: #721c24;
        border: 1px solid #f5c6cb;
      }

      .actions {
        display: flex;
        justify-content: space-between;
        margin-bottom: 20px;
        flex-wrap: wrap;
        gap: 10px;
      }

      .btn {
        padding: 10px 20px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        text-decoration: none;
        display: inline-block;
        transition: all 0.3s;
      }

      .btn-primary {
        background-color: #667eea;
        color: white;
      }

      .btn-primary:hover {
        background-color: #5568d3;
      }

      .btn-success {
        background-color: #28a745;
        color: white;
      }

      .btn-danger {
        background-color: #dc3545;
        color: white;
      }

      .btn-sm {
        padding: 5px 10px;
        font-size: 14px;
      }

      .search-form {
        display: flex;
        gap: 10px;
      }

      .search-form input {
        padding: 10px;
        border: 1px solid #ddd;
        border-radius: 5px;
        flex: 1;
      }

      table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 20px;
      }

      th,
      td {
        padding: 12px;
        text-align: left;
        border-bottom: 1px solid #ddd;
      }

      th {
        background-color: #667eea;
        color: white;
      }

      tr:hover {
        background-color: #f5f5f5;
      }

      .empty-state {
        text-align: center;
        padding: 40px;
        color: #666;
      }

      .actions-column {
        display: flex;
        gap: 5px;
      }

      .advanced-search-container {
        background-color: #f8f9fa;
        padding: 20px;
        border-radius: 8px;
        margin-bottom: 25px;
        border: 1px solid #e9ecef;
      }

      .advanced-search-title {
        font-size: 1.1rem;
        color: #495057;
        margin-bottom: 15px;
        font-weight: 600;
      }

      .advanced-form {
        display: flex;
        flex-wrap: wrap;
        gap: 15px;
        align-items: flex-end;
      }

      .form-group {
        display: flex;
        flex-direction: column;
        gap: 5px;
        flex: 1;
        min-width: 150px;
      }

      .form-group label {
        font-size: 0.9rem;
        color: #666;
      }

      .form-group input,
      .form-group select {
        padding: 10px;
        border: 1px solid #ddd;
        border-radius: 5px;
        width: 100%;
        background-color: white;
      }

      .btn-secondary {
        background-color: #6c757d;
        color: white;
      }

      .btn-secondary:hover {
        background-color: #5a6268;
      }

      .pagination-container {
        display: flex;
        justify-content: center;
        margin-top: 20px;
      }
      .pagination {
        display: flex;
        gap: 5px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>📦 Product Management System</h1>

      <!-- Success Message -->
      <div th:if="${message}" class="alert alert-success">
        <span th:text="${message}"></span>
      </div>

      <!-- Error Message -->
      <div th:if="${error}" class="alert alert-error">
        <span th:text="${error}"></span>
      </div>

      <!-- Actions -->
      <div class="actions">
        <a th:href="@{/products/new}" class="btn btn-primary">➕ Add New Product</a>

        <form th:action="@{/products/search}" method="get" class="search-form">
          <input type="text" name="keyword" th:value="${keyword}" placeholder="Search products..." />
          <button type="submit" class="btn btn-primary">🔍 Search</button>
        </form>
      </div>

      <div class="advanced-search-container">
        <div class="advanced-search-title">🛠️ Advanced Filter</div>
        <form th:action="@{/products}" method="get" class="advanced-form">
          <input type="hidden" name="sortBy" th:value="${sortBy}" />
          <input type="hidden" name="sortDir" th:value="${sortDir}" />

          <div class="form-group">
            <label>Product Name</label>
            <input type="text" name="name" th:value="${searchName}" placeholder="Contains..." />
          </div>

          <div class="form-group">
            <label>Category</label>
            <select name="category">
              <option value="">All Categories</option>
              <option
                th:each="cat : ${categories}"
                th:value="${cat}"
                th:text="${cat}"
                th:selected="${cat == searchCategory}"
              ></option>
            </select>
          </div>

          <div class="form-group">
            <label>Min Price</label>
            <input type="number" step="0.01" name="minPrice" th:value="${searchMinPrice}" placeholder="0.00" />
          </div>

          <div class="form-group">
            <label>Max Price</label>
            <input type="number" step="0.01" name="maxPrice" th:value="${searchMaxPrice}" placeholder="0.00" />
          </div>

          <div class="form-group" style="flex: 0 0 auto">
            <button type="submit" class="btn btn-primary">Apply Filters</button>
            <a th:href="@{/products}" class="btn btn-secondary" style="margin-left: 5px">Reset</a>
          </div>
        </form>
      </div>

      <!-- Products Table -->
      <div th:if="${products != null and !products.isEmpty()}">
        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>Code</th>

              <th>
                <a
                  th:href="@{/products(
                    sortBy='name', 
                    sortDir=${sortDir=='asc'?'desc':'asc'},
                    name=${searchName},
                    category=${searchCategory},
                    minPrice=${searchMinPrice},
                    maxPrice=${searchMaxPrice}
                  )}"
                >
                  Name
                  <span th:if="${sortBy=='name'}" th:text="${sortDir=='asc'?'↑':'↓'}"></span>
                </a>
              </th>

              <th>
                <a
                  th:href="@{/products(
                    sortBy='price', 
                    sortDir=${sortDir=='asc'?'desc':'asc'},
                    name=${searchName},
                    category=${searchCategory},
                    minPrice=${searchMinPrice},
                    maxPrice=${searchMaxPrice}
                  )}"
                >
                  Price
                  <span th:if="${sortBy=='price'}" th:text="${sortDir=='asc'?'↑':'↓'}"></span>
                </a>
              </th>

              <th>Quantity</th>

              <th>
                <a
                  th:href="@{/products(
                    sortBy='category', 
                    sortDir=${sortDir=='asc'?'desc':'asc'},
                    name=${searchName},
                    category=${searchCategory},
                    minPrice=${searchMinPrice},
                    maxPrice=${searchMaxPrice}
                  )}"
                >
                  Category
                  <span th:if="${sortBy=='category'}" th:text="${sortDir=='asc'?'↑':'↓'}"></span>
                </a>
              </th>

              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr th:each="product : ${products}">
              <td th:text="${product.id}">1</td>
              <td th:text="${product.productCode}">P001</td>
              <td th:text="${product.name}">Product Name</td>
              <td th:text="'$' + ${#numbers.formatDecimal(product.price, 1, 2)}">$99.99</td>
              <td th:text="${product.quantity}">10</td>
              <td th:text="${product.category}">Electronics</td>
              <td>
                <div class="actions-column">
                  <a th:href="@{/products/edit/{id}(id=${product.id})}" class="btn btn-success btn-sm">✏️ Edit</a>
                  <a
                    th:href="@{/products/delete/{id}(id=${product.id})}"
                    class="btn btn-danger btn-sm"
                    onclick="return confirm('Are you sure you want to delete this product?')"
                  >
                    🗑️ Delete
                  </a>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div th:if="${totalPages > 1}" class="pagination-container">
        <div class="pagination">
          <a
            th:if="${currentPage > 0}"
            th:href="@{/products/search(keyword=${keyword}, page=${currentPage - 1})}"
            class="btn btn-secondary btn-sm"
          >
            &laquo; Previous
          </a>

          <span th:each="i : ${#numbers.sequence(0, totalPages - 1)}">
            <a
              th:href="@{/products/search(keyword=${keyword}, page=${i})}"
              th:text="${i + 1}"
              th:class="${currentPage == i ? 'btn btn-primary btn-sm' : 'btn btn-secondary btn-sm'}"
            >
            </a>
          </span>

          <a
            th:if="${currentPage < totalPages - 1}"
            th:href="@{/products/search(keyword=${keyword}, page=${currentPage + 1})}"
            class="btn btn-secondary btn-sm"
          >
            Next &raquo;
          </a>
        </div>
      </div>

      <!-- Empty State -->
      <div th:if="${products == null or products.isEmpty()}" class="empty-state">
        <p>No products found. Add your first product!</p>
      </div>
    </div>
  </body>
</html>

```

### 4.2. Layout and Purpose

The list view is the **main page** of the application. It is responsible for:

- Showing success and error messages (flash attributes).
- Providing a “New Product” button.
- Providing a search form and advanced filter section.
- Rendering all products in an HTML table.
- Providing Edit and Delete buttons for each product.
- Optionally supporting sorting and pagination.

The page uses modern styling with gradient background and a centered white container.

### 4.3. Messages

At the top of the page, two conditional blocks display messages:

- A success alert when `message` is present.
- An error alert when `error` is present.

These sections satisfy the requirement **“Show success/error messages”**.

### 4.4. New Product Button

There is a primary button:

- Label: “➕ Add New Product”  
- Link: `th:href="@{/products/new}"`

This navigates to the controller’s new-product form and satisfies the requirement **“Add 'New Product' button”**.

### 4.5. Search Form

The simple search form is defined with:

- `th:action="@{/products/search}"`  
- Method: `GET`  
- One input named `"keyword"` with `th:value="{keyword}"`

On submit, it calls the controller’s search endpoint and displays the filtered products list. This fulfills the requirement **“Search form”**.


### 4.6. Product Table

The core part of the view is the products table:

- Uses `th:each="product : {products}"` to loop over all products.
- Displays the following columns:
  - `product.id`
  - `product.productCode`
  - `product.name`
  - `product.price` (formatted as currency)
  - `product.quantity`
  - `product.category`

Each row includes action buttons:

- **Edit**: `th:href="@{/products/edit/<built-in function id>(id=${product.id})}"`
- **Delete**: `th:href="@{/products/delete/<built-in function id>(id=${product.id})}"` with a JavaScript `confirm()` dialog.

This satisfies the requirement **“Display all products in a table”** and **“Edit and Delete buttons for each product”**.

### 4.8. Empty State and Pagination

- If `products` is empty, an “empty state” message is shown.
- Optional pagination controls are included for navigating through multiple pages when there are many products.

### 4.9. Screenshot Placement

![ex](images/ex4.png)

---

## 5. Product Form View – `product-form.html` (Task 4.3)

**File:** `src/main/resources/templates/product-form.html`

### 5.1. Source Code

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Product Form</title>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        padding: 20px;
      }

      .container {
        max-width: 600px;
        margin: 0 auto;
        background: white;
        border-radius: 10px;
        padding: 30px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      }

      h1 {
        color: #667eea;
        margin-bottom: 30px;
        text-align: center;
      }

      .form-group {
        margin-bottom: 20px;
      }

      label {
        display: block;
        margin-bottom: 5px;
        color: #333;
        font-weight: 500;
      }

      input,
      select,
      textarea {
        width: 100%;
        padding: 10px;
        border: 1px solid #ddd;
        border-radius: 5px;
        font-size: 14px;
      }

      textarea {
        resize: vertical;
        min-height: 100px;
      }

      .btn {
        padding: 12px 30px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        text-decoration: none;
        display: inline-block;
        margin-right: 10px;
        transition: all 0.3s;
      }

      .btn-primary {
        background-color: #667eea;
        color: white;
      }

      .btn-primary:hover {
        background-color: #5568d3;
      }

      .btn-secondary {
        background-color: #6c757d;
        color: white;
      }

      .btn-secondary:hover {
        background-color: #5a6268;
      }

      .button-group {
        margin-top: 30px;
        display: flex;
        justify-content: center;
      }

      .error {
        border-color: red;
      }
      .error-message {
        color: red;
        font-size: 12px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1 th:text="${product.id != null} ? '✏️ Edit Product' : '➕ Add New Product'">Product Form</h1>

      <form th:action="@{/products/save}" th:object="${product}" method="post">
        <input type="hidden" th:field="*{id}" />
        <div class="form-group">
          <label for="productCode">Product Code *</label>
          <input type="text" id="productCode" th:field="*{productCode}" th:errorclass="error" />
          <span th:if="${#fields.hasErrors('productCode')}" th:errors="*{productCode}" class="error-message"
            >Error</span
          >
        </div>

        <div class="form-group">
          <label for="name">Product Name *</label>
          <input type="text" id="name" th:field="*{name}" placeholder="Enter product name" required />
        </div>

        <div class="form-group">
          <label for="price">Price ($) *</label>
          <input type="number" id="price" th:field="*{price}" step="0.01" min="0" placeholder="0.00" required />
        </div>

        <div class="form-group">
          <label for="quantity">Quantity *</label>
          <input type="number" id="quantity" th:field="*{quantity}" min="0" placeholder="0" required />
        </div>

        <div class="form-group">
          <label for="category">Category *</label>
          <select id="category" th:field="*{category}" required>
            <option value="">Select category</option>
            <option value="Electronics">Electronics</option>
            <option value="Furniture">Furniture</option>
            <option value="Clothing">Clothing</option>
            <option value="Books">Books</option>
            <option value="Food">Food</option>
            <option value="Other">Other</option>
          </select>
        </div>

        <div class="form-group">
          <label for="description">Description</label>
          <textarea
            id="description"
            th:field="*{description}"
            placeholder="Enter product description (optional)"
          ></textarea>
        </div>

        <div class="button-group">
          <button type="submit" class="btn btn-primary">💾 Save Product</button>
          <a th:href="@{/products}" class="btn btn-secondary">❌ Cancel</a>
        </div>
      </form>
    </div>
  </body>
</html>

```

### 5.2. Purpose

This view is used for **both** adding a new product and editing an existing product. It is bound to a `Product` model object and posts form data back to the controller.

### 5.3. Dynamic Title

The `<h1>` title is rendered dynamically using Thymeleaf:

- If `product.id` is not null → “✏️ Edit Product”.
- Else → “➕ Add New Product”.

This satisfies the requirement that **title changes based on add/edit mode**.

### 5.4. Form Binding

Key Thymeleaf attributes:

- `th:action="@{/products/save}"`  
  → Submits to the controller’s `saveProduct` method.

- `th:object="{product}"`  
  → Binds the form to the `Product` model attribute.

A hidden field `<input type="hidden" th:field="*{id}" />` carries the product ID for edit operations. If the ID is null, the save operation will create a new product.

### 5.5. Fields

The form includes all required fields:

- `productCode` – text input, required, with validation error display.
- `name` – product name, required.
- `price` – numeric input with step 0.01 and minimum 0.
- `quantity` – numeric input with minimum 0.
- `category` – dropdown with predefined options (Electronics, Furniture, Clothing, Books, Food, Other).
- `description` – textarea, optional.

This satisfies the requirement **“All fields present: productCode, name, price, quantity, category, description.”**

### 5.6. Buttons

At the bottom of the form:

- **Save Product** button:
  - Type: `submit`.
  - Submits the form to `/products/save`.
- **Cancel** button:
  - `th:href="@{/products}"`.
  - Returns to the list page without saving changes.

This satisfies the requirement **“Save and Cancel buttons work.”**

---

## 6. End-to-End CRUD Flow via Browser

After completing Exercise 4, the full user interaction flow through the web interface works as follows:

1. **List Products**  
   - The user navigates to `/products`.  
   - The controller returns `product-list.html` with the full list of products added to the model.

2. **Add New Product**  
   - The user clicks “Add New Product”.  
   - The controller returns `product-form.html` with an empty `Product` object.  
   - After filling out the form and clicking “Save Product”, the form submits a POST request to `/products/save`.  
   - The controller saves the product through the service layer and redirects back to `/products` with a success message.

3. **Edit Existing Product**  
   - The user clicks “Edit” on a specific product row.  
   - The controller retrieves the product by its `id` and returns `product-form.html` pre-filled with existing data.  
   - After editing and saving, the updated information is persisted into the database and displayed on the list.

4. **Delete Product**  
   - The user clicks “Delete” and confirms the dialog.  
   - The controller calls `deleteProduct` in the service layer, removes the product, and redirects to `/products` with a confirmation message.

5. **Search Products**  
   - The user types a keyword into the “Search products...” field and submits the form.  
   - The controller calls `searchProducts(keyword)` and returns a filtered product list using the same `product-list.html` template.


# LAB 7 – EXERCISE 5: ADVANCED SEARCH (REPORT)

> **📸 Screenshot Placeholder**  

![images](images/ex4.png)

---

## 1. Exercise Overview

Exercise 5 extends the product management application by adding a complete **Advanced Search System**.  
Unlike simple keyword search, this feature allows users to filter products using:

- Name (contains text)
- Category (exact match)
- Minimum price
- Maximum price
- Pagination for large result sets

This report explains **how the backend logic works**, how the **controller and service process search criteria**,  
and **how the UI triggers and displays the results**—without listing actual code, focusing solely on logic and system behavior.

---

## 2. Multi‑Criteria Search Logic (Task 5.1)

### 2.1 How the Repository Query Works

The repository uses a **JPQL dynamic query** that checks each filter only when the user actually provides it.

**Logic flow:**

1. If the user types a **name**, the query filters products whose names *contain* that keyword.  
2. If the user selects a **category**, the query restricts results strictly to that category.  
3. If the user enters a **minimum price**, the query filters products priced **greater than or equal** to that value.  
4. If the user enters a **maximum price**, it filters products **less than or equal** to that value.  
5. If any field is **empty**, that filter is ignored automatically.

Because the repository query uses `(:param IS NULL OR condition)`,  
Spring Data only applies conditions that the user explicitly provided.

**Result:**  
The repository returns a list of all products that match every provided condition.

---

### 2.2 How the Service Layer Handles the Logic

The service acts as a **bridge** between the controller and the repository.

**Responsibilities:**

- Accept search parameters from the controller.
- Normalize inputs:
  - Convert empty strings into `null`.
  - Validate price values.
- Pass all prepared parameters to the repository.
- Return the filtered product list back to the controller.

The service does not contain search logic—it delegates filtering to the repository query.

---

### 2.3 How the Controller Handles Advanced Search Requests

When the user submits the advanced search form:

1. The controller receives name, category, minPrice, maxPrice as request parameters.
2. It forwards these parameters to the service.
3. It receives the filtered results.
4. It adds the results to the UI model.
5. It also adds:
   - The selected name
   - The selected category
   - The minimum and maximum price
   so the UI can **persist the search values** in the form after reloading.
6. Returns the `"product-list"` view.

**User experience:**  
The page reloads showing only the filtered products, with the search fields still filled with the values used.

---

### 2.4 How the View Triggers the Search

`product-list.html` includes an **advanced search form** with fields for:

- Name  
- Category  
- Minimum price  
- Maximum price  

When the user clicks **Apply Filters**:

1. The form submits a GET request to `/products/advanced-search`.
2. The request contains all entered criteria.
3. The controller processes them and returns the filtered product list.

Because it is a GET request, the URL encodes all filters, e.g.:

```
/products/advanced-search?name=phone&category=Electronics&minPrice=500
```

---

### 2.5 What Happens After the Search Returns Results

After the filtering:

- The same `product-list` page is rendered.
- The product table now only contains matching results.
- Search fields retain their previous values.
- If no items match:
  - The table displays an empty state message.

---

## 3. Category Filter Logic (Task 5.2)

### 3.1 Repository Category Extraction

A repository method retrieves **all distinct product categories** from the database.

**Purpose:**

- Ensures the dropdown shows only categories that actually exist in the DB.
- Prevents hardcoding categories in the HTML.

---

### 3.2 Controller Category Handling

When loading the product list page:

1. The controller requests all unique categories from the service.
2. Adds them to the model as `"categories"`.
3. If the user selected a category, it adds `"selectedCategory"` to preserve the dropdown state.

---

### 3.3 How the UI Displays Categories

The dropdown in the view:

- Loops through `"categories"`.
- Shows each one as a selectable option.
- Automatically sets `"selected"` on the currently chosen category.
- Automatically resubmits the form when the user changes the category.

**User experience:**

- Selecting a category instantly reloads the page with filtered products.
- No need to click any button.

---

## 4. Pagination Logic (Task 5.3)

### 4.1 Repository with Pageable Support

A pagination‑enabled method allows retrieving:

- Only a subset of results (e.g., 10 per page)
- Total number of pages
- Current page index

This prevents the system from loading thousands of products at once.

---

### 4.2 Controller Pagination Handling

When the user performs a paginated search:

1. The controller receives:
   - `keyword`
   - `page` (defaults to 0)
   - `size` (defaults to 10)
2. It creates a `PageRequest` object to instruct Spring Data how many results to fetch.
3. Calls the paginated service method.
4. Adds to the UI:
   - Current page number
   - Total pages
   - The list of products for only this page

---

### 4.3 How Pagination Appears on the UI

The UI displays:

- “Previous” button  
- “Next” button  
- Page numbers  
- Disabled buttons when reaching first/last page  

Clicking a page link sends a GET request such as:

```
/products/search?keyword=phone&page=2
```

The page reloads with the next subset of results.

**Effect:**  
Smooth navigation across large datasets.

---

## 5. End-to-End Workflow Summary

1. User enters advanced filter criteria.  
2. UI sends GET request with parameters.  
3. Controller validates and forwards inputs.  
4. Service prepares parameters and calls repository.  
5. Repository query applies all relevant filters.  
6. Controller receives results and prepares UI model.  
7. View displays filtered results with preserved filter values.  
8. Optional: User navigates pages using pagination controls.

Every part—UI, controller, service, repository—works together to create a complete advanced search system.

---

## 6. Mapping to Exercise 5 Evaluation Criteria

### Task 5.1 – Multi-Criteria Search (6 points)

| Requirement | Points | Completed |
|------------|--------|-----------|
| Name contains | 1 | ✔ |
| Category exact match | 1 | ✔ |
| Min price filter | 1 | ✔ |
| Max price filter | 1 | ✔ |
| Multi-condition repository query | 1 | ✔ |
| Controller + Service integration | 1 | ✔ |

---

### Task 5.2 – Category Filter (3 points)

| Requirement | Points | Completed |
|------------|--------|-----------|
| Distinct categories query | 1 | ✔ |
| Category dropdown in view | 1 | ✔ |
| Selected category preserved in UI | 1 | ✔ |

---

### Task 5.3 – Pagination (3 points)

| Requirement | Points | Completed |
|------------|--------|-----------|
| Pageable search repository method | 1 | ✔ |
| Controller handles pagination params | 1 | ✔ |
| View renders pagination controls | 1 | ✔ |

---

## 7. Conclusion

Exercise 5 introduces a fully functional **Advanced Product Search System**, combining:

- Optional multi‑criteria filtering  
- Auto-updating category dropdown  
- Paginated search results  

These features significantly improve the usability of the application when dealing with a large product dataset.

# EXERCISE 6 – VALIDATION (REPORT)

> **📸 Screenshot Placeholder**  

![images](images/ex6.png)

---

## 1. Overview

Exercise 6 introduces server-side validation to ensure that users cannot submit invalid or incomplete product information. Validation occurs across three layers:

1. Entity-level validation (`Product.java`)
2. Controller-level validation handling (`ProductController.java`)
3. UI-level validation feedback (`product-form.html`)

These components work together to prevent invalid data from being persisted while giving users clear feedback on what must be corrected.

---

## 2. Validation Flow Summary

When the user clicks **Save Product**, the following flow occurs:

1. **User submits form** → The controller receives a bound `Product` object.
2. The controller attempts validation using:
   ```
   @Valid @ModelAttribute("product") Product product
   ```
3. If any rule is violated, Spring fills a `BindingResult` object with error messages.
4. The controller checks:
   ```
   if (result.hasErrors()) return "product-form";
   ```
5. The form reloads with:
   - Red borders for invalid fields
   - Field-specific error messages
6. If validation succeeds, the controller saves the product and redirects.

This creates a continuous loop:  
User → Validation → Fix input → Resubmit → Success.

---

## 3. Entity-Level Validation (Product.java)

Validation rules enforce strict constraints on product fields:

### Product Code
- Must not be blank  
- Length between 3–20 characters  
- Must match pattern: starts with **P** followed by numbers  
- Example: `P001`, `P1000`

### Name
- Required  
- 3–100 characters  

### Price
- Required  
- Must be greater than 0  
- Must not exceed 999999.99  

### Quantity
- Required  
- Cannot be negative  

### Category
- Required  

These constraints ensure data consistency and prevent malformed or incomplete products from entering the database.

---

## 4. Controller-Level Validation (ProductController.java)

The controller performs validation checks before saving a product.

### Key mechanisms:

### 1. `@Valid` triggers validation
Spring automatically validates the `Product` object against entity annotations.

### 2. `BindingResult` captures errors
If any field fails validation:
```
result.hasErrors() == true
```

The controller then returns the form again:
```
return "product-form";
```

### 3. On success
If there are no errors, the product is saved and the user is redirected with a success message.

---

## 5. UI-Level Validation (product-form.html)

Thymeleaf displays validation errors next to each invalid field.

### Field Highlighting
```
<input th:field="*{productCode}" th:errorclass="error" />
```
Invalid fields gain a red border.

### Error Messages
```
<span th:if="${#fields.hasErrors('productCode')}"
      th:errors="*{productCode}"
      class="error-message"></span>
```

This shows the exact error message generated from validation annotations.

When the controller returns `"product-form"` with errors, Thymeleaf automatically checks `BindingResult` and displays:

- Error messages  
- Error styling  

The user clearly sees what needs correction.

---

## 6. Full Validation Flow (Code Interaction Summary)

### Step 1 — User submits invalid form  
Entity validation rules run automatically.

### Step 2 — Errors detected  
Spring stores errors in `BindingResult`.

### Step 3 — Controller sees validation errors  
Controller returns the same form so the user can correct input.

### Step 4 — View shows errors  
Thymeleaf visualizes errors using `th:errors` and CSS.

### Step 5 — User fixes input and resubmits  
If input is valid, product is saved successfully.

---

## 7. Evaluation Criteria Mapping

### Task 6.1 — Entity Validation (5 points)
- Required fields enforced ✔  
- Size constraints ✔  
- Regex for productCode ✔  
- Numeric validation ✔  
- No negative values ✔  

### Task 6.2 — Controller Validation (3 points)
- Uses `@Valid` ✔  
- Uses `BindingResult` ✔  
- Returns form on error ✔  

### Task 6.3 — Error Display (2 points)
- Uses `th:errorclass` ✔  
- Uses `th:errors` ✔  

---

## 8. Conclusion

Exercise 6 adds a complete validation system ensuring that:

- Data is clean and safe before saving  
- Users immediately see what they did wrong  
- Invalid products can never reach the database  

Validation across entity, controller, and view layers produces a robust user experience and strong data integrity.


# LAB 7 – EXERCISE 7: SORTING & FILTERING (REPORT)

![images](images/ex7.png)
---

## 1. Exercise Overview

Exercise 7 adds **sorting and filtering** on top of the existing product list page.  
The main goals are:

1. Allow users to **sort** products (e.g., by name, price, quantity) in both **ascending** and **descending** order.
2. Allow users to **filter** products by category while **preserving the current sorting**.
3. Combine both sorting and filtering so that the user can see, for example, “All Electronics sorted by Price (High → Low)”.

This exercise focuses on how the **controller**, **service layer**, and **view** cooperate to:

- Receive sorting and filtering parameters from the URL
- Load the correct data from the database
- Render a dynamic UI with clickable column headers and category filters

---

## 2. High-Level Flow

When the user visits `/products`, clicks on a column header, or chooses a category, the following steps occur:

1. The **view** (product-list page) builds a link or submits a form that includes parameters like `sortBy`, `sortDir`, and `category`.
2. The **controller** reads these request parameters using `@RequestParam`.
3. Based on these parameters, the controller decides:
   - Whether to sort the products
   - Whether to filter by category
4. The controller calls the **service layer** with the appropriate sorting and filtering options.
5. The service layer delegates to the **repository**, which performs the actual database query (sorted and/or filtered).
6. The controller adds the resulting product list and the current sorting/filtering state to the **model**.
7. The **view** uses this model data to render:
   - The product table
   - The active sort arrows (↑/↓)
   - The selected category

The result is a flexible interface where the user can interactively sort and filter without losing context.

---

## 3. Task 7.1 – Add Sorting (5 points)

### 3.1 Controller Logic for Sorting

The controller’s `listProducts` method is extended with two query parameters:

- `sortBy` → which field to sort by (e.g., `"name"`, `"price"`, `"quantity"`)
- `sortDir` → direction (`"asc"` or `"desc"`), with `"asc"` as default

Conceptual method signature:

```java
@GetMapping
public String listProducts(
    @RequestParam(required = false) String sortBy,
    @RequestParam(defaultValue = "asc") String sortDir,
    Model model) {
    // ...
}
```

**Logic inside the controller:**

1. If `sortBy` is **null** → no sorting parameter was provided  
   → The controller calls a simple service method to get all products in default order.

2. If `sortBy` is **not null** → user clicked on a sortable column  
   → The controller builds a `Sort` object based on `sortBy` and `sortDir`:
   - When `sortDir` is `"asc"`, the sort is ascending.
   - When `sortDir` is `"desc"`, the sort is descending.

3. The controller calls an overloaded service method like:  
   `productService.getAllProducts(sort)`

4. The resulting product list is added to the model as `"products"`.

5. The controller also adds `"sortBy"` and `"sortDir"` to the model so the view can display the current sort state (and render the correct arrow).

### 3.2 Service Layer Support

The service layer is updated to support sorting:

- Original method: `getAllProducts()` (no sort)
- New method: `getAllProducts(Sort sort)`

The sorted method simply forwards the `Sort` object to the repository, for example:

```java
productRepository.findAll(sort);
```

This keeps the sorting logic centralized inside the service and repository layers.

### 3.3 View: Sortable Column Headers

In `product-list.html`, column headers become clickable links. For example, for the **Name** column:

```html
<th>
    <a th:href="@{/products(sortBy='name', sortDir=${sortDir=='asc' ? 'desc' : 'asc'})}">
        Name
        <span th:if="${sortBy=='name'}"
              th:text="${sortDir=='asc' ? '↑' : '↓'}"></span>
    </a>
</th>
```

**How this works logically:**

- When the user clicks on **Name**, the browser navigates to `/products?sortBy=name&sortDir=...`.
- The `sortDir` toggles between `"asc"` and `"desc"` each time the user clicks.
- The `<span>` element displays `↑` or `↓` depending on the current direction stored in the model.

This creates a very intuitive UX:
- Single click changes sorting direction.
- The current sorted column is visually highlighted by an arrow.

---

## 4. Task 7.2 – Filter by Category (3 points)

Sorting alone is not enough; users also need to **filter products by category** (e.g., only Electronics, Furniture, etc.).

### 4.1 Controller Logic for Category Filter

To support category filtering, the controller can accept an additional parameter:

```java
@RequestParam(required = false) String category
```

**Logic idea:**

1. If `category` is null or empty → return all products (respecting sorting if provided).
2. If `category` is present → only list products that belong to that category.

The key requirement of Task 7.2 is:  
> “Add category filter buttons/dropdown that **maintains sorting**.”

This means when the user changes the category:

- The current `sortBy` and `sortDir` should be preserved.
- The controller must receive all three parameters at the same time.

So, both controller and view must pass `category`, `sortBy`, and `sortDir` together.

### 4.2 View: Category Filter UI

In the view, a dropdown or buttons are used to represent categories. The important part is how links are built:

- If using buttons, each category button links to something like:  
  `/products?category=Electronics&sortBy=name&sortDir=asc`

- If using a `<select>` dropdown with auto-submit, the `<form>` includes hidden inputs for `sortBy` and `sortDir` so sorting state is preserved.

**Result:**

- User can first sort by name or price.
- Then choose a category and still maintain the chosen sort order.

---

## 5. Task 7.3 – Combined Sorting and Filtering (2 points)

Task 7.3 requires **sorting and filtering to work together in a single interface**.

### 5.1 Combined Controller Logic

In practice, the controller’s `listProducts` method now needs to consider three factors:

1. `sortBy`  (which field)
2. `sortDir` (direction)
3. `category` (filter)

A typical logic sequence:

1. Determine sorting:  
   - If `sortBy` is null → no custom sort.  
   - Else → build `Sort` object.

2. Determine filtering:  
   - If `category` is null or empty → get **all products** (maybe sorted).  
   - Else → get products by **specific category** (and apply sorting to that subset).  

The service can provide methods such as:

- `getAllProducts()`  
- `getAllProducts(Sort sort)`  
- `getProductsByCategory(String category)`  
- `getProductsByCategory(String category, Sort sort)`  

The controller chooses the appropriate method based on which parameters are present.

### 5.2 Combined View Behavior

The view is responsible for **preserving sorting and filtering parameters** in all links:

- Column header links (sorting) must keep the current `category` parameter.
- Category filter (dropdown/buttons) must keep current `sortBy` and `sortDir`.

For example, the “Name” column link might become:

```html
<a th:href="@{/products(
    sortBy='name',
    sortDir=${sortDir=='asc' ? 'desc' : 'asc'},
    category=${selectedCategory}
)}">
    Name
    <span th:if="${sortBy=='name'}"
          th:text="${sortDir=='asc' ? '↑' : '↓'}"></span>
</a>
```

This way:

- When the user is viewing **Electronics only** and clicks **Name**, they still stay in the Electronics category, but now sorted by name.

---

## 6. End-to-End Example Scenario

To see how everything works together, consider this user scenario:

1. User opens `/products` → sees all products, unsorted (or default sort).  
2. User clicks on the **Price** column → page reloads with `/products?sortBy=price&sortDir=asc`.  
3. User selects the **Furniture** category → page reloads with `/products?category=Furniture&sortBy=price&sortDir=asc`.  
4. User clicks on the **Price** column again → `/products?category=Furniture&sortBy=price&sortDir=desc`.  
5. The table now shows **only Furniture** products, sorted by **Price (high → low)**.

During this whole process:

- The controller reads all parameters and delegates to the correct service methods.
- The service fetches the correct subset of data, with correct sorting.
- The view builds correct URLs to maintain state across interactions.

---

## 7. Mapping to Exercise 7 Evaluation Criteria

### Task 7.1 – Add Sorting (5 points)

- Controller accepts `sortBy` and `sortDir` parameters ✔  
- Controller builds `Sort` object ✔  
- Service provides `getAllProducts(Sort sort)` ✔  
- Repository uses `findAll(sort)` (or equivalent) ✔  
- View displays clickable sortable column headers with arrows ✔  

### Task 7.2 – Filter by Category (3 points)

- Category filter (buttons/dropdown) available on the list page ✔  
- Controller receives `category` parameter ✔  
- Sorting is preserved when category is changed ✔  

### Task 7.3 – Combined Sorting & Filtering (2 points)

- Sorting and filtering work simultaneously ✔  
- UI stays consistent when combining sorting and category filters ✔  

---

## 8. Conclusion

Exercise 7 upgrades the product list into a flexible, user-friendly view that supports:

- Sorting by different fields in both directions
- Filtering by category
- Maintaining the combination of current sort and filter

This makes the application feel more like a real-world product catalog and prepares the codebase for additional features such as pagination or more complex filters.
