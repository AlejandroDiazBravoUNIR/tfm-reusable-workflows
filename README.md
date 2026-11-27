# tfm-reusable-workflows

Biblioteca central de workflows y acciones compuestas que usan el resto de repositorios de la plataforma.

## Workflows reutilizables (`workflow_call`)
| Fichero | Uso |
|---|---|
| `.github/workflows/terraform.yml` | `plan`, `apply` o `destroy` de Terraform con backend S3 y OIDC |
| `.github/workflows/container-ci.yml` | Test, build, escaneo Trivy, push a ECR y despliegue en ECS |

## Acciones compuestas
| Ruta | Uso |
|---|---|
| `.github/actions/dispatch-and-wait` | Lanza un workflow en otro repo y espera su resultado |
| `.github/actions/create-from-template` | Crea un repo desde un template y resuelve placeholders en la rama `feature/placeholding` |
| `.github/actions/merge-placeholding` | Fusiona `feature/placeholding` en `main` y activa los workflows del repo |
| `.github/actions/port-get-entity` | Recupera propiedades de una entidad de Port por blueprint e identificador |
| `.github/actions/port-workflow-report` | Escribe mensajes y el resultado en una ejecución de Port Workflows |
| `.github/actions/port-upsert` | Crea o actualiza una entidad en el catálogo de Port |
