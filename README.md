# AWS Activities — Portafolio de Aprendizaje

Repositorio de prácticas y laboratorios de AWS desarrollados durante mi formación en desarrollo de software en **Riwi**.

Cada laboratorio documenta comandos reales, evidencias y reflexiones sobre los servicios estudiados.

---

## Objetivo

Construir un portafolio técnico que demuestre el uso práctico de los principales servicios de AWS, aplicando buenas prácticas de seguridad, automatización con AWS CLI y principios de mínimo privilegio.

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| AWS CLI v2 | Automatización y administración de recursos |
| Ubuntu Linux | Sistema operativo de trabajo |
| IAM | Gestión de identidades y accesos |
| Amazon S3 | Almacenamiento de objetos |
| Markdown | Documentación técnica |
| Git / GitHub | Control de versiones y portafolio |

---

## Servicios AWS estudiados

- **IAM** — Identity and Access Management
  - Users, Groups, Roles, Policies, Tags
- **Amazon S3** — Simple Storage Service *(próximamente)*
- **Amazon EC2** — Elastic Compute Cloud *(próximamente)*

---

## Índice de laboratorios

| # | Laboratorio | Servicio | Estado |
|---|---|---|---|
| 01 | [IAM – User Lifecycle Management](./IAM/user-lifecycle/README.md) | IAM | ✅ Documentado |

---

## Estructura del proyecto

```
aws-activities/
│
├── README.md                        ← Este archivo
├── .gitignore                       ← Reglas de seguridad para Git
│
└── IAM/
    └── user-lifecycle/
        ├── README.md                ← Guía completa del laboratorio
        ├── commands.md              ← Todos los comandos AWS CLI
        ├── evidence.md              ← Tabla de evidencias y capturas
        ├── reflection.md            ← Preguntas de reflexión
        └── screenshots/             ← Capturas de pantalla de la práctica
            └── .gitkeep
```

---

## Seguridad

> ⚠️ Este repositorio **nunca** debe contener credenciales de AWS.
>
> No publiques: Access Key IDs, Secret Access Keys, tokens de sesión, ARNs de cuentas privadas ni archivos `~/.aws/credentials` o `~/.aws/config`.
>
> Las credenciales deben gestionarse fuera del repositorio. Consulta [`IAM/user-lifecycle/README.md`](./IAM/user-lifecycle/README.md) para más detalles.

---

## Autor

**Kevin Mendoza**
Estudiante de Desarrollo de Software — Riwi
GitHub: [@KevinMendoza04](https://github.com/KevinMendoza04)
