# Despliegue de la aplicación en Google Cloud

Esta wiki describe la arquitectura propuesta y el plan de implementación para desplegar la aplicación de reservas de vuelos en el proyecto de GCP `kata-e1-reserva-vuelo`.

**Estado:** propuesta inicial. El código, el motor SQL, los permisos y la configuración real del proyecto están pendientes de verificación.

## Arquitectura propuesta

```mermaid
flowchart TB
    user["Usuario"] -->|"HTTPS"| hosting["Firebase Hosting<br/>Frontend estático"]
    hosting -->|"HTTPS / API"| lb["Balanceador HTTPS"]
    subgraph gcp["Google Cloud: kata-e1-reserva-vuelo"]
        subgraph vpc["VPC privada"]
            lb --> service["Service de Kubernetes"]
            subgraph gke["GKE Autopilot"]
                service --> backend["Pods del backend"]
            end
            backend -->|"Conexión privada"| sql["Cloud SQL"]
        end
        backend --> secrets["Secret Manager"]
        registry["Artifact Registry"] -.->|"Imagen"| backend
    end
```

El frontend se distribuye como archivos estáticos. El navegador llama a la API del backend mediante HTTPS. GKE ejecuta el backend y Cloud SQL almacena los datos. La entrada pública al backend no implica que los nodos de Kubernetes o la base de datos deban tener IP pública.

```mermaid
flowchart LR
    repo["Repositorio GitHub"] --> actions["GitHub Actions"]
    actions -->|"Terraform"| infra["Infraestructura GCP"]
    actions -->|"Imagen y despliegue"| backend["Backend en GKE"]
    actions -->|"Archivos estáticos"| frontend["Firebase Hosting"]
```

## Componentes

| Componente | Función |
|---|---|
| Proyecto GCP | Agrupa recursos, permisos y facturación. |
| VPC y subnet | Conectividad privada para el clúster y servicios. |
| GKE Autopilot | Ejecuta los contenedores del backend. |
| Cloud SQL | Base de datos relacional administrada con IP privada. |
| Private Services Access | Conecta la VPC con Cloud SQL usando direcciones privadas. |
| Balanceador HTTPS | Expone la API del backend. |
| Firebase Hosting | Publica el frontend estático por HTTPS. |
| Artifact Registry | Almacena las imágenes del backend. |
| Secret Manager | Almacena secretos de la aplicación. |
| Cloud Logging y Monitoring | Registros, métricas y alertas. |
| Cloud Storage | Almacena el estado remoto de Terraform. |
| GitHub Actions | Valida y despliega los cambios del repositorio. |
| Workload Identity Federation | Permite que GitHub se autentique en GCP con credenciales temporales. |

## Documentos

- [Plan detallado de implementación](Plan-de-implementacion)
- [Especificación funcional](Especificacion-funcional)
- [Especificación técnica y plan de desarrollo](Especificacion-tecnica-y-plan-de-desarrollo)
- [Arquitectura y decisiones técnicas](Arquitectura-y-decisiones-tecnicas)
- [Ejemplos de API y frontend](Ejemplos-de-API-y-frontend)
- [Planeación y pase a producción](Planeacion-y-pase-a-produccion)
- [Bitácora del proyecto](Bitacora-del-proyecto)
- [Uso de inteligencia artificial](Uso-de-inteligencia-artificial)

## Decisiones pendientes

- Revisar código, dependencias, Dockerfiles y migraciones existentes.
- Confirmar el motor SQL y las necesidades de la aplicación.
- Definir región, presupuesto, rangos de red y nombre de dominio si aplica.
- Comprobar acceso al proyecto y permisos de despliegue de `festem200` y `festem2000@gmail.com`.
- Confirmar que el frontend se puede compilar como sitio estático y definir sus rutas SPA.
- Definir conectividad segura desde GitHub Actions al endpoint de Kubernetes.

La propuesta no representa recursos ya creados. El despliegue puede generar costos aunque la aplicación tenga poco tráfico.
