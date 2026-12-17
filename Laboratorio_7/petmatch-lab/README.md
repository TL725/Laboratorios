# Laboratorio 7: PetMatch: aplicación web con Spring Boot

Construir una aplicación web para gestionar mascotas.

## Requisitos

Java 21 y Maven (incluido como `mvnw`)

## Temas

- Controladores, servicios y repositorio en memoria
- Vistas con Thymeleaf
- Pruebas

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
- `repository/InMemoryPetRepository.java`
- `service/PetService.java`
- `PetmatchLabApplicationTests.java (prueba)`
- `controller/PetControllerIntegrationTests.java (prueba)`
- `repository/InMemoryPetRepositoryTests.java (prueba)`
- `service/PetServiceTests.java (prueba)`
