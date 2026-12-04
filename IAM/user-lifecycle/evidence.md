# Evidencias — IAM User Lifecycle Management

---

## Tabla de evidencias

| # | Etapa | Descripción | Screenshot | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| 01 | Identity Verification | Salida de `get-caller-identity` con el perfil admin-kevin | ![01](./screenshots/01-identity-verification.png) | ARN del usuario admin-kevin confirmado | ✅ Completado |
| 02 | User Creation | Respuesta JSON de `create-user` para `dev-kem` | ![02](./screenshots/02-user-creation.png) | Usuario `dev-kem` creado exitosamente | ✅ Completado |
| 03 | User Inspection | Salida de `get-user` mostrando el ARN de `dev-kem` | ![03](./screenshots/03-user-inspection.png) | ARN y datos del usuario confirmados | ✅ Completado |
| 04 | Tag Management | Salida de `list-user-tags` con las tres etiquetas | ![04](./screenshots/04-tag-management.png) | Tags `Environment`, `Project` y `ManagedBy` registradas | ✅ Completado |
| 05 | User Renaming | Salida de `get-user` mostrando el nuevo ARN con `lector-kem` | ![05](./screenshots/05-user-renaming.png) | Usuario renombrado, ARN actualizado con `lector-kem` | ✅ Completado |
| 06 | Policy Attachment | Salida de `list-attached-user-policies` con `AmazonEC2ReadOnlyAccess` | ![06](./screenshots/06-policy-attachment.png) | Política `AmazonEC2ReadOnlyAccess` adjunta correctamente | ✅ Completado |
| 07 | Access Key Creation | Respuesta JSON de `create-access-key` (sin el Secret) | ![07](./screenshots/07-access-key-creation.png) | Access Key generada para `lector-kem` | ✅ Completado |
| 08 | CLI Profile Configuration | Salida de `get-caller-identity` con el perfil `lector-kem` | ![08](./screenshots/08-cli-profile-configuration.png) | Perfil `lector-kem` configurado y verificado | ✅ Completado |
| 09a | Permission Testing — Allowed | Salida de `describe-regions` sin error | ![09a](./screenshots/09a-permission-allowed.png) | Listado de regiones EC2 exitoso | ✅ Completado |
| 09b | Permission Testing — Denied | Error `AccessDenied` al intentar crear un bucket S3 | ![09b](./screenshots/09b-permission-denied-s3.png) | `AccessDenied` confirmado — sin permisos S3 | ✅ Completado |
| 09c | Permission Testing — Denied | Error `UnauthorizedOperation` al intentar ejecutar una instancia | ![09c](./screenshots/09c-permission-denied-ec2.png) | `UnauthorizedOperation` confirmado — solo lectura EC2 | ✅ Completado |
| 10 | Policy Detachment | Salida de `list-attached-user-policies` con lista vacía | ![10](./screenshots/10-policy-detachment.png) | `AttachedPolicies: []` — política retirada correctamente | ✅ Completado |
| 11 | Access Key Deletion | Salida de `list-access-keys` antes de eliminar | ![11](./screenshots/11-access-key-deletion.png) | Access Key identificada y eliminada | ✅ Completado |
| 12 | User Deletion | Comando `delete-user` ejecutado sin error | ![12](./screenshots/12-user-deletion.png) | Usuario eliminado sin error (exit code 0) | ✅ Completado |
| 13 | Final Verification | Error `NoSuchEntity` al buscar `lector-kem` | ![13](./screenshots/13-final-verification.png) | `NoSuchEntity` confirmado — usuario no existe | ✅ Completado |
