# Laboratorio 8: PetMatch: formularios, validación y CRUD

Crear, ver, editar y eliminar mascotas desde formularios.

## Requisitos

Java 21 y Maven (incluido como `mvnw`)

## Temas

- HTTP y formularios
- DTO y validación
- CRUD
- Pruebas y depuración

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
