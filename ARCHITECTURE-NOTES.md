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
