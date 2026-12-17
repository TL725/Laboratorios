# Laboratorio 10: PetMatch: relaciones, reglas y transacciones

Relacionar mascotas con solicitudes de apoyo y proteger las reglas.

## Requisitos

Java 21 y Maven (incluido como `mvnw`) · MariaDB

## Temas

- Relaciones JPA
- Estados y transiciones
- Transacciones
- Excepciones y pruebas

## Cómo ejecutar

Entrar a la carpeta petmatch-lab y ejecutar:

```bash
./mvnw spring-boot:run     # en Windows: .\mvnw.cmd spring-boot:run
./mvnw test                # pruebas
```

## Archivos

- `PetmatchLabApplication.java`
- `controller/HomeController.java`
- `controller/PageErrorHandler.java`
- `controller/PetController.java`
- `controller/SupportRequestController.java`
- `dto/PetForm.java`
- `dto/SupportRequestForm.java`
- `exception/BusinessRuleException.java`
- `exception/ResourceNotFoundException.java`
- `model/Pet.java`
- `model/RequestStatus.java`
- `model/SupportRequest.java`
- `model/SupportType.java`
- `repository/PetRepository.java`
- `repository/SupportRequestRepository.java`
- `service/PetService.java`
- `service/SupportRequestService.java`
- `PetmatchLabApplicationTests.java (prueba)`
- `controller/PetControllerIntegrationTests.java (prueba)`
- `controller/SupportRequestControllerIntegrationTests.java (prueba)`
- `model/SupportRequestTests.java (prueba)`
- `repository/PetRepositoryTests.java (prueba)`
- `repository/SupportRequestRepositoryTests.java (prueba)`
- `service/PetServiceTests.java (prueba)`
- `service/SupportRequestServiceTests.java (prueba)`
- `service/SupportRequestTransactionIntegrationTests.java (prueba)`
