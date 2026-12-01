# Architecture Notes

## Layer audit

- A — Pass. No controller has a repository field or calls a repository.
- B — Pass. ProductService does not use any HTTP classes like ResponseEntity or HttpStatus.
- C — Pass. Every ProductController method is one line that calls one service method. CustomerController still builds a sample customer itself, because there is no customer service yet.
- D — Fixed. There was no exception handler before, so I added GlobalExceptionHandler with @RestControllerAdvice. The service throws ProductNotFoundException and only the handler turns it into a 404 with a JSON message.
- E — Pass. ProductService uses the ProductRepository interface, not InMemoryProductRepository.
- F — Pass. Every class uses constructor injection. There is no @Autowired and no "new ProductService" or "new InMemoryProductRepository" in src/main/java.
- G — Pass. The only fields in the controller and service are final collaborators. The only data is the store map inside the repository.

I also changed POST /products to return 201 Created instead of 200, because it creates a new product.

## Architecture rationale

### 1. The architecture
The app uses three layers. ProductController only deals with HTTP requests, ProductService holds the rules (like the price and discount checks and the not-found error), and InMemoryProductRepository stores the products behind the ProductRepository interface. GlobalExceptionHandler turns errors into status codes.

### 2. Why it is a good design
ProductService only knows the ProductRepository interface, which it gets through its constructor, so the rules and the storage are loosely coupled. Each class also has one job, so the classes are easy to read and change. The two patterns used are Dependency Injection and Repository.

### 3. Evidence
The sequence diagram (docs/diagrams/post-sequence.png) shows POST /products going through every layer and returning 201. The class diagram (docs/diagrams/class-diagram.png) shows the service pointing at the interface. ProductServiceTest replaces the repository with a Mockito mock, and the layer audit above shows no layer is skipped.

### 4. Trade-off
The products are only kept in memory, which keeps the project simple but means all data is lost when the app restarts. To use a database I would write a new class that implements ProductRepository, and ProductService would not need to change.

## Self-audit

| LO | Evidence | Status |
|---|---|---|
| LO1 | Private fields with checks in Product.setPrice and applyDiscount; abstract Product with DigitalProduct and PhysicalProduct; getSummary() overridden and used through List<Product>; Discountable interface | Done |
| LO2 | GlobalExceptionHandler gives 404; POST gives 201; constructor injection everywhere. DELETE still returns 200 instead of 204 | Not sure |
| LO3 | Three layers with no violations (layer audit above); ProductRepository interface; 20 passing tests with Mockito. No @WebMvcTest yet | Missing |
| LO4 | Architecture rationale above; TESTING-NOTES.md. Sustainability and ethics points not written yet | Missing |
| LO5 | docs/diagrams/class-diagram.png, docs/diagrams/post-sequence.png, docs/images Swagger screenshots, one commit per activity | Done |

## Still to do

1. Add one @WebMvcTest for GET /products/{id} (found and 404) — by 5 Dec 2026
2. Write the sustainability and ethics points (after Lecture 10) — by 10 Dec 2026
3. Ask my tutor if DELETE should return 204 instead of 200, and change it if needed — by 8 Dec 2026
