# Comandos AWS CLI — IAM User Lifecycle

Todos los comandos utilizan el perfil `admin-kem` (perfil administrador) excepto en la etapa de pruebas, donde se usa el perfil `lector-kem`.

> ⚠️ No ejecutes estos comandos sin revisar primero que tienes el perfil administrador configurado correctamente.

---

## Etapa 1 — Identity Verification

Verificar que el perfil administrador está activo y la cuenta es la correcta antes de crear cualquier recurso.

```bash
aws sts get-caller-identity --profile admin-kem
```

**Propósito:** Confirma el Account ID, el ARN y el UserID del perfil activo.  
**Resultado esperado:** JSON con `UserId`, `Account` y `Arn` del usuario administrador.

---

## Etapa 2 — User Creation

Crear el usuario IAM con el nombre `dev-kem`.

```bash
aws iam create-user \
  --user-name dev-kem \
  --profile admin-kem
```

**Propósito:** Crea el usuario en la cuenta. Recién creado no tiene permisos ni credenciales.  
**Resultado esperado:** JSON con los datos del nuevo usuario, incluyendo su ARN y la fecha de creación.

---

## Etapa 3 — User Inspection

Consultar los datos del usuario recién creado.

```bash
aws iam get-user \
  --user-name dev-kem \
  --profile admin-kem
```

**Propósito:** Verifica que el usuario existe y obtiene su ARN completo.  
**Resultado esperado:** JSON con `UserName`, `UserId`, `Arn` y `CreateDate`.

Listar todos los usuarios de la cuenta para confirmar que aparece:

```bash
aws iam list-users --profile admin-kem
```

**Propósito:** Vista general de todos los usuarios IAM en la cuenta.  
**Resultado esperado:** Array JSON con todos los usuarios. `dev-kem` debe aparecer en la lista.

---

## Etapa 4 — Tag Management

Agregar etiquetas al usuario para clasificarlo.

```bash
aws iam tag-user \
  --user-name dev-kem \
  --tags \
    Key=Environment,Value=Dev \
    Key=Project,Value=riwi-aws-training \
    Key=ManagedBy,Value=aws-cli \
  --profile admin-kem
```

**Propósito:** Organizar el recurso con metadatos. Útil en entornos reales para facturación, auditoría y búsqueda.  
**Resultado esperado:** El comando no devuelve salida si ejecuta correctamente (exit code 0).

Verificar que las tags se guardaron:

```bash
aws iam list-user-tags \
  --user-name dev-kem \
  --profile admin-kem
```

**Propósito:** Confirma que las tres etiquetas quedaron registradas.  
**Resultado esperado:** JSON con la lista de tags asociadas al usuario.

---

## Etapa 5 — User Renaming

IAM no tiene un comando directo de renombrado. Se usa `update-user` para cambiar el nombre.

```bash
aws iam update-user \
  --user-name dev-kem \
  --new-user-name lector-kem \
  --profile admin-kem
```

**Propósito:** Cambia el nombre del usuario de `dev-kem` a `lector-kem`.  
**Resultado esperado:** Sin salida si ejecuta correctamente. El ARN anterior queda invalidado.

Verificar el nuevo nombre y ARN:

```bash
aws iam get-user \
  --user-name lector-kem \
  --profile admin-kem
```

**Propósito:** Confirma el nuevo nombre y observa que el ARN ahora contiene `lector-kem`.  
**Resultado esperado:** JSON con `UserName: lector-kem` y un ARN actualizado.

---

## Etapa 6 — Policy Attachment

Adjuntar la política gestionada `AmazonEC2ReadOnlyAccess` al usuario.

```bash
aws iam attach-user-policy \
  --user-name lector-kem \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess \
  --profile admin-kem
```

**Propósito:** Otorga al usuario permisos de lectura sobre EC2. Aplica el principio de mínimo privilegio.  
**Resultado esperado:** Sin salida si ejecuta correctamente.

Verificar que la política quedó adjunta:

```bash
aws iam list-attached-user-policies \
  --user-name lector-kem \
  --profile admin-kem
```

**Propósito:** Lista las políticas directamente adjuntas al usuario.  
**Resultado esperado:** JSON con `PolicyName: AmazonEC2ReadOnlyAccess` y su ARN.

---

## Etapa 7 — Access Key Creation

Crear las credenciales de acceso programático para `lector-kem`.

```bash
aws iam create-access-key \
  --user-name lector-kem \
  --profile admin-kem
```

**Propósito:** Genera el par Access Key ID / Secret Access Key que permite a `lector-kem` autenticarse desde la CLI.  
**Resultado esperado:** JSON con `AccessKeyId` y `SecretAccessKey`.

> ⚠️ **IMPORTANTE:** Esta es la única vez que AWS muestra el `SecretAccessKey`. Guárdalo en un lugar seguro fuera del repositorio. Nunca lo publiques en GitHub.

Anota el `AccessKeyId` que se generó (lo necesitarás en la siguiente etapa). El formato es similar a: `AKIAIOSFODNN7EXAMPLE`.

---

## Etapa 8 — CLI Profile Configuration

Configurar un perfil independiente en AWS CLI para usar las credenciales de `lector-kem`.

```bash
aws configure --profile lector-kem
```

Cuando se solicite, ingresa:
- **AWS Access Key ID:** el `AccessKeyId` generado en la etapa anterior
- **AWS Secret Access Key:** el `SecretAccessKey` generado en la etapa anterior
- **Default region name:** `us-east-1`
- **Default output format:** `json`

**Propósito:** Permite ejecutar comandos como `lector-kem` sin afectar el perfil administrador.  
**Resultado esperado:** El perfil queda guardado en `~/.aws/credentials` y `~/.aws/config` (fuera del repositorio).

Verificar que el perfil funciona:

```bash
aws sts get-caller-identity --profile lector-kem
```

**Propósito:** Confirma que el nuevo perfil está activo y muestra el ARN de `lector-kem`.  
**Resultado esperado:** JSON con el `Arn` que contiene `lector-kem`.

---

## Etapa 9 — Permission Testing

### Acción permitida — Listar instancias EC2

```bash
aws ec2 describe-instances --profile lector-kem
```

**Propósito:** Verifica que `AmazonEC2ReadOnlyAccess` permite listar instancias.  
**Resultado esperado:** JSON con la lista de instancias EC2 (puede estar vacía si no hay instancias en la región, pero no devuelve error).

### Acción permitida — Listar regiones EC2

```bash
aws ec2 describe-regions --profile lector-kem
```

**Propósito:** Segunda verificación de una acción de lectura permitida.  
**Resultado esperado:** JSON con la lista de regiones de AWS.

### Acción denegada — Intentar crear un bucket S3

```bash
aws s3 mb s3://test-lector-kem-bucket --profile lector-kem
```

**Propósito:** Demuestra que el usuario no tiene permisos fuera de EC2 de solo lectura.  
**Resultado esperado:** Error `AccessDenied`. El usuario solo tiene `AmazonEC2ReadOnlyAccess`.

### Acción denegada — Intentar ejecutar una instancia EC2

```bash
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --profile lector-kem
```

**Propósito:** Demuestra que ReadOnly no permite acciones de escritura ni en el mismo servicio EC2.  
**Resultado esperado:** Error `UnauthorizedOperation`. Solo tiene permisos de lectura en EC2.

---

## Etapa 10 — Policy Detachment

Retirar la política `AmazonEC2ReadOnlyAccess` del usuario.

```bash
aws iam detach-user-policy \
  --user-name lector-kem \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess \
  --profile admin-kem
```

**Propósito:** Revoca los permisos del usuario. Después de esto no puede ejecutar ninguna acción.  
**Resultado esperado:** Sin salida si ejecuta correctamente.

Verificar que ya no tiene políticas:

```bash
aws iam list-attached-user-policies \
  --user-name lector-kem \
  --profile admin-kem
```

**Resultado esperado:** JSON con `AttachedPolicies: []` (lista vacía).

---

## Etapa 11 — Access Key Deletion

Listar las Access Keys del usuario para obtener el `AccessKeyId`:

```bash
aws iam list-access-keys \
  --user-name lector-kem \
  --profile admin-kem
```

**Resultado esperado:** JSON con el `AccessKeyId` activo. Copia ese valor para el siguiente comando.

Eliminar la Access Key (reemplaza `AKIAIOSFODNN7EXAMPLE` con el ID real):

```bash
aws iam delete-access-key \
  --user-name lector-kem \
  --access-key-id AKIAIOSFODNN7EXAMPLE \
  --profile admin-kem
```

**Propósito:** AWS requiere eliminar todas las Access Keys antes de poder eliminar el usuario.  
**Resultado esperado:** Sin salida si ejecuta correctamente.

---

## Etapa 12 — User Deletion

Eliminar el usuario `lector-kem`.

```bash
aws iam delete-user \
  --user-name lector-kem \
  --profile admin-kem
```

**Propósito:** Elimina el usuario de la cuenta. Solo funciona si el usuario no tiene recursos adjuntos (políticas, keys, etc.).  
**Resultado esperado:** Sin salida si ejecuta correctamente.

---

## Etapa 13 — Final Verification

Confirmar que el usuario ya no existe:

```bash
aws iam get-user \
  --user-name lector-kem \
  --profile admin-kem
```

**Resultado esperado:** Error `NoSuchEntity`. Confirma que el usuario fue eliminado correctamente.

Confirmar en la lista general de usuarios:

```bash
aws iam list-users --profile admin-kem
```

**Resultado esperado:** JSON con la lista de usuarios. `lector-kem` no debe aparecer.

Confirmar que no quedan Access Keys asociadas al usuario eliminado:

```bash
aws iam list-access-keys \
  --user-name lector-kem \
  --profile admin-kem
```

**Resultado esperado:** Error `NoSuchEntity`. El usuario ya no existe.
