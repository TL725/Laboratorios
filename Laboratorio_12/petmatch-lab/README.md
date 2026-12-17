# Laboratorio 12: PetMatch: API REST

Ofrecer la información en formato JSON de forma segura.

## Requisitos

Java 21 y Maven (incluido como `mvnw`) · MariaDB

## Temas

- HTTP, REST y JSON
- DTO y mapeadores
- Controladores REST
- Seguridad de la API

## Cómo ejecutar

Entrar a la carpeta petmatch-lab y ejecutar:

```bash
./mvnw spring-boot:run     # en Windows: .\mvnw.cmd spring-boot:run
./mvnw test                # pruebas
```

## Archivos

- `PetmatchLabApplication.java`
- `api/controller/PetRestController.java`
- `api/controller/SupportRequestRestController.java`
- `api/dto/ApiErrorResponse.java`
- `api/dto/PetRequest.java`
- `api/dto/PetResponse.java`
- `api/dto/SupportRequestRequest.java`
- `api/dto/SupportRequestResponse.java`
- `api/error/RestApiExceptionHandler.java`
- `api/mapper/PetApiMapper.java`
- `api/mapper/SupportRequestApiMapper.java`
- `controller/AdminController.java`
- `controller/HomeController.java`
- `controller/LoginController.java`
- `controller/NavigationModelAdvice.java`
- `controller/PageErrorHandler.java`
- `controller/PetController.java`
- `controller/ProfileController.java`
- `controller/RegistrationController.java`
- `controller/SupportRequestController.java`
- `dto/PetForm.java`
- `dto/ProfileView.java`
- `dto/RegistrationForm.java`
- `dto/SupportRequestForm.java`
- `exception/BusinessRuleException.java`
- `exception/DuplicateEmailException.java`
- `exception/ResourceNotFoundException.java`
- `model/AppUser.java`
- `model/Pet.java`
- `model/RequestStatus.java`
- `model/SupportRequest.java`
- `model/SupportType.java`
- `model/UserRole.java`
- `repository/AppUserRepository.java`
- `repository/PetRepository.java`
- `repository/SupportRequestRepository.java`
- `security/DatabaseUserDetailsService.java`
- `security/SecurityConfig.java`
- `service/PetService.java`
- `service/ProfileService.java`
- `service/RegistrationService.java`
- `service/SupportRequestService.java`
- `PetmatchLabApplicationTests.java (prueba)`
- `api/controller/RestApiIntegrationTests.java (prueba)`
- `api/mapper/PetApiMapperTests.java (prueba)`
- `controller/PetControllerIntegrationTests.java (prueba)`
- `controller/ProfileControllerIntegrationTests.java (prueba)`
- `controller/RegistrationControllerIntegrationTests.java (prueba)`
- `controller/SupportRequestControllerIntegrationTests.java (prueba)`
- `model/SupportRequestTests.java (prueba)`
- `repository/AppUserRepositoryTests.java (prueba)`
- `repository/PetRepositoryTests.java (prueba)`
- `repository/SupportRequestRepositoryTests.java (prueba)`
- `security/DatabaseUserDetailsServiceTests.java (prueba)`
- `security/LoginIntegrationTests.java (prueba)`
- `security/SecurityRoutesIntegrationTests.java (prueba)`
- `service/PetServiceTests.java (prueba)`
- `service/RegistrationServiceTests.java (prueba)`
- `service/SupportRequestServiceTests.java (prueba)`
- `service/SupportRequestTransactionIntegrationTests.java (prueba)`
