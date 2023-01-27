For the CLI, we used JUnit to create unit-test cases to ensure the correctness of all our commands. JUnit is sufficient for our test cases.

## Tests Performed

### Add Category Test 

#### Happy test

Adding two categories with different names should be successful. The “favored” field should also be matched to the given comment. 

#### Sad test

When trying to add a new test with the same name as an existing test. It will fail and through an exception.

### Add Item Test 

#### Happy test 

Adding an item to an existing test with a unique name will be successful. 

#### Sad test 

Adding an item with the same name as an existing item to the same category is not allowed. It will fail and through an exception.

### Delete Category Test 

#### Happy test 

Deleting an existing category will be successful. 

#### Sad test 

Deleting a non-existing category is not permitted. It will fail and through an exception.

### Delete Item Test 

#### Happy test

Deleting an existing item from an existing category will be successful. 

#### Sad test 

Deleting a non-existing item is not permitted. It will fail and through an exception.

### List Category Test 

#### Happy test

Without any conditions, a user may list all the existing categories.

### List Item Test 

#### Happy test 

Listing all items from an existing category will be successful. 

#### Sad test

Asking for listing items from a non-existing category is not permitted. It will fail and through an exception.

### Modify Category Test 

#### Happy test

Modifying an existing category will be successful. 

#### Sad test

Modifying a non-existing category is not permitted. It will fail and through an exception.

### Modify Item Test 

#### Happy test

Modifying an existing item of an existing category will be successful. 

#### Sad test

Modifying a non-existing item is not permitted. It will fail and through an exception.