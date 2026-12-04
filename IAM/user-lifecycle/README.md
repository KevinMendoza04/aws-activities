# Laboratorio 01 — IAM User Lifecycle Management

Implementación del ciclo de vida completo de un usuario IAM utilizando exclusivamente **AWS CLI v2** sobre Ubuntu Linux.

---

## Objetivo

Demostrar el flujo completo de administración de un usuario IAM: creación, configuración de permisos, uso con credenciales propias, y eliminación segura de todos los recursos creados.

---

## Conceptos fundamentales de IAM

| Concepto | Descripción |
|---|---|
| **IAM User** | Identidad permanente asociada a una persona o aplicación. Tiene credenciales propias. |
| **IAM Policy** | Documento JSON que define qué acciones están permitidas o denegadas sobre qué recursos. |
| **Access Key** | Par de credenciales (Key ID + Secret) que permite a un usuario autenticarse desde la CLI o APIs. |
| **ARN** | Amazon Resource Name. Identificador único de cualquier recurso en AWS. |
| **Tag** | Etiqueta clave-valor que permite organizar, clasificar y buscar recursos. |
| **Principio de mínimo privilegio** | Otorgar solo los permisos estrictamente necesarios para la tarea, ni más ni menos. |

---

## Prerrequisitos

Antes de ejecutar esta práctica necesitas:

- [ ] Cuenta AWS activa con un usuario administrador configurado.
- [ ] AWS CLI v2 instalado en Ubuntu.
- [ ] Perfil administrador configurado en `~/.aws/` (fuera del repositorio).
- [ ] Acceso a una terminal Linux.

### Verificar que AWS CLI está instalado

```bash
aws --version
```

Resultado esperado: `aws-cli/2.x.x Python/3.x.x Linux/...`

---

## Configuración de AWS CLI

### Perfil administrador (ya debe existir antes de comenzar)

El perfil administrador se configura una sola vez y **nunca se sube al repositorio**.

```bash
aws configure --profile admin-kem
```

Ingresa cuando se solicite:
- AWS Access Key ID
- AWS Secret Access Key
- Default region name: `us-east-1`
- Default output format: `json`

> ⚠️ El archivo `~/.aws/credentials` contiene tus credenciales reales. Nunca lo copies a este repositorio.

---

## Desarrollo de la actividad

La actividad se ejecuta en 13 etapas. Los comandos detallados están en [`commands.md`](./commands.md). Las evidencias se registran en [`evidence.md`](./evidence.md).

| Etapa | Acción |
|---|---|
| 1 | Verificar la identidad administrativa |
| 2 | Crear el usuario `dev-kem` |
| 3 | Consultar datos y ARN del usuario |
| 4 | Agregar Tags al usuario |
| 5 | Renombrar el usuario a `lector-kem` |
| 6 | Adjuntar la política `AmazonEC2ReadOnlyAccess` |
| 7 | Crear Access Keys para `lector-kem` |
| 8 | Configurar un perfil CLI independiente para `lector-kem` |
| 9 | Probar acciones permitidas y denegadas con ese perfil |
| 10 | Retirar la política del usuario |
| 11 | Eliminar las Access Keys |
| 12 | Eliminar el usuario |
| 13 | Verificar que no queden recursos de la práctica |

---

## Resultados esperados

- El usuario `dev-kem` se crea sin permisos. No puede ejecutar ninguna acción hasta recibir una política.
- Al renombrar a `lector-kem` el ARN cambia, porque el ARN incluye el nombre del usuario.
- Con `AmazonEC2ReadOnlyAccess`, el usuario puede listar instancias EC2 pero no puede crearlas ni modificarlas.
- Después de retirar la política, todas las acciones devuelven `AccessDenied`.
- Al final de la práctica no debe quedar ningún usuario, política adjunta ni Access Key creados durante el laboratorio.

---

## Buenas prácticas de seguridad

1. **Mínimo privilegio**: adjunta solo la política que la tarea requiere.
2. **Access Keys como secretos**: trátelas igual que una contraseña. Nunca las pongas en código, repositorios ni mensajes.
3. **Elimina lo que no usas**: Access Keys y usuarios sin uso activo son superficie de ataque.
4. **Prefiere IAM Roles**: para aplicaciones en EC2, Lambda u otros servicios de AWS, usa Roles en lugar de Access Keys. Los Roles no generan credenciales estáticas.
5. **Nunca uses el usuario root**: para operaciones cotidianas, usa siempre usuarios IAM con permisos específicos.
6. **Activa MFA**: en usuarios con permisos elevados, especialmente el usuario administrador.

---

## Archivos del laboratorio

| Archivo | Contenido |
|---|---|
| [`commands.md`](./commands.md) | Todos los comandos AWS CLI organizados por etapa |
| [`evidence.md`](./evidence.md) | Tabla de evidencias con capturas de pantalla |
| [`reflection.md`](./reflection.md) | Preguntas de reflexión para responder después de la práctica |
| [`screenshots/`](./screenshots/) | Carpeta donde se guardan las capturas de pantalla |
