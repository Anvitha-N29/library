# Library Management System - Exception Handling

This project demonstrates a custom exception hierarchy for a small library management system.

## Concepts Covered

- Custom checked exceptions
- Custom unchecked exceptions
- Exception hierarchy design
- `try-catch-finally`
- `try-with-resources`
- Exception chaining
- Handling exceptions at the right layer

## Project Structure

```text
src/
  com/example/library/
    LibraryApplication.java
    domain/
    exception/
    repository/
    service/
```

## Compile

```powershell
javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
```

## Run

```powershell
java -cp out com.example.library.LibraryApplication
```

## Exception Design

Checked exceptions are used for business rules that callers are expected to handle:

- `BookNotFoundException`
- `BookUnavailableException`
- `ExpiredLibraryCardException`
- `UnpaidFinesException`
- `DamagedBookException`

Unchecked exceptions are used for infrastructure failures:

- `CatalogueAccessException`

The repository converts low-level `IOException` problems into `CatalogueAccessException` using exception chaining.
