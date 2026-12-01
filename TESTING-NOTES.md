# Testing Notes

I wrote 23 JUnit tests for the product classes, the service, the repository and the controller, and they found two bugs: negative prices and discounts over 20% were allowed, so I fixed both.

In ProductServiceTest I used a Mockito fake repository, so if a test fails I know the problem is in the service, not in the storage, and ProductControllerTest uses @WebMvcTest to check that the endpoints return 200, 404 and 204.

Coverage for ProductService went from 56% to 100% after I added tests for search and summaries, but Person, HelloController and CustomerController are still not tested.
