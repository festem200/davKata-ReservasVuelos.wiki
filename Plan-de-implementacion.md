# Plan de implementación en GCP

## Objetivo y orden

Preparar un ambiente inicial de desarrollo para la aplicación en `kata-e1-reserva-vuelo`, siguiendo este orden: **infraestructura → Kubernetes → Firebase Hosting → GitHub Actions**. El frontend y backend permanecen en el repositorio `festem200/davKata-ReservasVuelos`.

## Seguimiento de la demo temporal

Estado al 3 de diciembre de 2026. [Milestones](https://github.com/festem200/davKata-ReservasVuelos/milestones) · [Infraestructura](https://github.com/festem200/davKata-ReservasVuelos/issues/149) · [Backend](https://github.com/festem200/davKata-ReservasVuelos/issues/160) · [Frontend](https://github.com/festem200/davKata-ReservasVuelos/issues/161) · [Actions](https://github.com/festem200/davKata-ReservasVuelos/issues/162) · [Retirada](https://github.com/festem200/davKata-ReservasVuelos/issues/163).

- Fase 0: stack, pruebas y accesos verificados. La región elegida es Santiago; falta medir latencia y cerrar la estimación y los controles de costos.
- Fase 1: red privada, NAT, Artifact Registry, GKE Autopilot y PostgreSQL 18 privados aplicados; estado remoto privado y versionado. Quedan pendientes verificaciones de seguridad, alertas y el procedimiento de retirada.
- Fase 2: la imagen conjunta pasó las pruebas y está ejecutándose en GKE; el usuario de aplicación conecta con PostgreSQL mediante el proxy cifrado y se cargaron 558 salidas de diciembre. El certificado HTTPS está activo y se verificaron la búsqueda, la apertura de SSE y el acceso administrativo. La reserva completa en el ambiente publicado sigue pendiente.
- Fase 3: **desviación temporal para la demo**: el frontend compilado se sirve junto al backend desde GKE para conservar un solo origen, sesiones y SSE. Firebase Hosting, el frontend separado y sus verificaciones siguen pendientes del plan original; no se consideran terminados por esta solución temporal.
- Fase 4: OIDC desde GitHub a GCP se comprobó y el workflow conjunto verificó el origen de la promoción, pasó las pruebas, construyó la imagen y realizó el rollout. La primera ejecución esperó sin éxito el certificado; la repetición completó la verificación HTTPS correctamente. Faltan automatización independiente de infraestructura y frontend, políticas obligatorias de ramas, y pruebas de reversión.

El ambiente debe retirarse el 3 de diciembre a las 12:00 p. m. hora de Bogotá. **La retirada no está automatizada**; confirmar la evidencia y los datos que deben conservarse antes de eliminar recursos.

## Fase 0. Diagnóstico y preparación

- [x] Acceder al código completo y comprobar el estado de Git, rama y cambios existentes.
- [x] Identificar tecnologías, comandos de compilación y pruebas, configuración y puertos de frontend y backend.
- [x] Revisar `shared/` y otras dependencias que deban activar más de un flujo.
- [x] Identificar motor SQL, migraciones, credenciales y necesidades de persistencia.
- [x] Confirmar que `festem200` tiene acceso de escritura al repositorio y puede crear PR.
- [ ] Confirmar que `festem2000@gmail.com` accede al proyecto y verificar permisos de IAM y políticas de organización.
- [ ] Confirmar facturación, región, cuotas, APIs habilitadas y presupuesto; estimar costos antes de crear recursos.
- [ ] Confirmar que el proyecto admite Firebase y que el frontend puede generarse como contenido estático.

**Resultado:** decisiones técnicas confirmadas y alcance del primer ambiente acordado.

## Fase 1. Infraestructura con Terraform

### 1.1 Preparación inicial

- [ ] Definir estructura `infra/`, versiones de Terraform y proveedores, y variables por ambiente.
- [ ] Preparar bootstrap para el bucket privado de estado remoto, versionado, permisos y protección apropiada; migrar el estado inicial de forma controlada.
- [ ] Identificar APIs necesarias y permisos para habilitarlas.
- [ ] Separar recursos iniciales de identidad y estado para evitar dependencias circulares.

### 1.2 Red

- [x] Crear VPC personalizada y subnet regional con acceso privado a Google cuando corresponda.
- [x] Definir rangos no superpuestos para nodos, Pods y Services; validar tamaños y redes existentes.
- [x] Reservar rango para Private Services Access y conectar Service Networking para Cloud SQL.
- [ ] Definir nodos privados, acceso administrativo al clúster y reglas de red.
- [x] Evaluar salida a internet y configurar Cloud NAT y Cloud Router si son necesarios.

### 1.3 Servicios y seguridad

- [x] Crear Artifact Registry para imágenes de contenedor.
- [ ] Crear GKE Autopilot, definiendo acceso a API, identidad, red y observabilidad.
- [ ] Crear Cloud SQL con motor por confirmar, IP privada, copias de seguridad y capacidad acorde al presupuesto.
- [ ] Configurar secretos e identidades con privilegios mínimos; evitar guardar valores sensibles en Git o en el estado cuando sea posible.
- [ ] Definir la entrada HTTPS y sus recursos, evitando que Terraform y el controlador de GKE administren el mismo recurso.
- [ ] Configurar presupuesto y alertas. Las alertas no detienen automáticamente los gastos.
- [x] Ejecutar `terraform fmt`, `terraform validate` y revisar `terraform plan` antes de aplicar.

**Resultado:** red, clúster, base de datos y servicios base disponibles. La aplicación aún no está desplegada.

## Fase 2. Backend en Kubernetes

- [ ] Crear o adaptar Dockerfile según la tecnología real y probar la imagen localmente.
- [ ] Construir imagen identificada por commit y publicarla en Artifact Registry.
- [ ] Preparar manifiestos o Kustomize en `k8s/`: namespace, Deployment, Service, configuración e identidad.
- [ ] Definir requests y limits, sondas de inicio y salud, réplicas y estrategia de actualización.
- [ ] Configurar acceso a Cloud SQL por IP privada; evaluar Cloud SQL Auth Proxy y su identidad.
- [ ] Preparar migraciones como Job controlado, idempotencia y procedimiento de recuperación.
- [ ] Configurar entrada HTTPS, certificados y CORS para el dominio del frontend.
- [ ] Desplegar y comprobar rollout, logs, conexión a SQL y funciones principales.

**Resultado:** API accesible por HTTPS y conectada a la base de datos, con pruebas básicas satisfactorias.

## Fase 3. Frontend en Firebase Hosting

- [ ] Preparar configuración de Firebase en el mismo proyecto, previa verificación de compatibilidad y permisos.
- [x] Definir y probar el comando de compilación y directorio de salida.
- [ ] Configurar `firebase.json`, archivos estáticos y rewrites necesarios para rutas SPA.
- [ ] Configurar la URL HTTPS de la API por ambiente; no incluir secretos en el frontend.
- [ ] Publicar la primera versión y comprobar HTTPS, navegación directa, recarga y llamadas a la API.
- [ ] Verificar CORS, caché y plan de reversión de versiones.

**Resultado:** frontend publicado y flujo completo probado contra el backend.

## Fase 4. GitHub Actions

- [x] Crear Workload Identity Federation para GitHub, con restricciones de repositorio y rama y credenciales temporales.
- [ ] Definir identidades y permisos separados para infraestructura, backend y frontend.
- [ ] Resolver conectividad del runner al endpoint de GKE; nodos privados no implican por sí solos un endpoint administrativo privado.
- [ ] Crear `.github/workflows/infra.yml`: formato y validación; `plan` en PR y `apply` al integrar en la rama definida.
- [ ] Crear `.github/workflows/backend.yml`: pruebas, imagen con SHA, publicación, migración controlada, rollout y verificación.
- [ ] Crear `.github/workflows/frontend.yml`: pruebas, compilación, publicación en Firebase y verificación.
- [ ] Usar filtros de rutas que cubran archivos compartidos, configuración y cambios en los propios workflows; incluir ejecución manual.
- [ ] Establecer permisos mínimos de `GITHUB_TOKEN`, fijar versiones de acciones y separar configuración por ambiente.
- [ ] Evitar despliegues simultáneos conflictivos con concurrencia y bloqueo de estado; coordinar cambios que requieran nueva infraestructura antes del backend o frontend.
- [ ] Probar PR y merge de cada componente, fallos, reintentos y reversión.

**Resultado:** despliegues repetibles y separados para cada componente del monorepositorio.

## Criterios de cierre

- [ ] Infraestructura reproducible y estado remoto protegido.
- [ ] Backend operativo en GKE y base de datos accesible de forma privada.
- [ ] Frontend estático operativo mediante HTTPS.
- [ ] Flujos de GitHub probados con los permisos previstos.
- [ ] Costos, accesos, procedimientos de recuperación y pendientes documentados.

## Consideraciones

- `terraform plan` en PR no debe exponer secretos ni entregar credenciales de escritura a código no confiable.
- La creación inicial del backend remoto y de la identidad de GitHub requiere bootstrap antes de que el pipeline pueda administrar esos recursos.
- El contenido de la wiki es una propuesta; los archivos y permisos del proyecto deben verificarse antes de implementar.
