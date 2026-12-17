# Laboratorio 11: PetMatch: seguridad con Spring Security

Permitir registro, inicio de sesión y permisos por rol.

## Requisitos

Java 21 y Maven (incluido como `mvnw`) · MariaDB

## Temas

- Autenticación y autorización
- Contraseñas codificadas
- Sesiones
- Roles

## Cómo ejecutar

Entrar a la carpeta petmatch-lab y ejecutar:

```bash
./mvnw spring-boot:run     # en Windows: .\mvnw.cmd spring-boot:run
./mvnw test                # pruebas
```

## Archivos

- `PetmatchLabApplication.java`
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
