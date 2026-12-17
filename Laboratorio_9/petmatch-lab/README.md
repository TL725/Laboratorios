# Laboratorio 9: PetMatch: base de datos con JPA y MariaDB

Guardar la información de forma permanente.

## Requisitos

Java 21 y Maven (incluido como `mvnw`) · MariaDB

## Temas

- Base de datos relacional
- Entidades JPA
- Spring Data JPA
- Consultas SQL

## Cómo ejecutar

Entrar a la carpeta petmatch-lab y ejecutar:

```bash
./mvnw spring-boot:run     # en Windows: .\mvnw.cmd spring-boot:run
./mvnw test                # pruebas
```

## Archivos

- `PetmatchLabApplication.java`
- `controller/HomeController.java`
- `controller/PetController.java`
- `dto/PetForm.java`
- `model/Pet.java`
- `repository/PetRepository.java`
- `service/PetService.java`
- `PetmatchLabApplicationTests.java (prueba)`
- `controller/PetControllerIntegrationTests.java (prueba)`
- `repository/PetRepositoryTests.java (prueba)`
- `service/PetServiceTests.java (prueba)`
