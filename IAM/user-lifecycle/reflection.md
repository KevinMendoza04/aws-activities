# Reflexión — IAM User Lifecycle Management

Responde estas preguntas después de completar la práctica. No hay respuestas únicas correctas; lo importante es que documentes lo que observaste y lo que aprendiste.

---

## Preguntas

---

### 1. ¿Qué podía hacer el usuario justo después de crearlo, antes de adjuntarle una política? ¿Por qué?

> *Responde aquí después de completar la práctica.*
>
> Pista: intenta ejecutar algún comando con el perfil `lector-kem` antes de adjuntar la política y observa el resultado.

**Respuesta:**

---

### 2. En el error `AccessDenied`, ¿qué información proporciona AWS?

> *Responde aquí después de completar la práctica.*
>
> Pista: revisa el mensaje de error completo que devuelve la CLI. ¿Menciona el usuario, la acción, el recurso?

**Respuesta:**

---

### 3. ¿Por qué cambió el ARN al renombrar el usuario?

> *Responde aquí después de completar la práctica.*
>
> Pista: observa la estructura del ARN antes y después del renombrado. ¿Qué parte del ARN cambió?

**Respuesta:**

---

### 4. ¿Por qué AWS obliga a eliminar las Access Keys antes de borrar el usuario?

> *Responde aquí después de completar la práctica.*
>
> Pista: piensa en qué pasaría si una aplicación todavía estuviera usando esas credenciales.

**Respuesta:**

---

### 5. ¿Qué pasaría si hubiéramos utilizado `AdministratorAccess` en lugar de permisos de solo lectura?

> *Responde aquí después de completar la práctica.*
>
> Pista: compara lo que puede hacer `AmazonEC2ReadOnlyAccess` versus lo que permite `AdministratorAccess`.

**Respuesta:**

---

### 6. ¿En qué situación real estaría justificado utilizar `AdministratorAccess`?

> *Responde aquí después de completar la práctica.*
>
> Pista: piensa en roles de trabajo específicos, no en usuarios genéricos.

**Respuesta:**

---

## Aprendizajes generales

*Espacio libre para anotar cualquier observación adicional, error que cometiste y cómo lo resolviste, o algo que te haya sorprendido durante la práctica.*

**Notas:**

