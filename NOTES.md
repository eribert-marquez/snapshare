# Notas de CI/CD y Despliegue en Kubernetes — `snapshare`

Este documento resume las decisiones tomadas al adaptar el fork de `snapshare` para desplegarlo en el clúster Kubernetes (`eribert-snapshare`) sin modificar el código fuente de la aplicación.

---

## 1. Limpieza de workflows heredados del repositorio original

El fork de `emverwell/snapshare` incluía workflows y configuración diseñados para el repositorio original en Vercel:
- **Conservados y adaptados** ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):
  - `lint` (`npm run lint`)
  - `typecheck` (`npx next typegen` + `npx tsc --noEmit`)
  - `test` (`npm test` — 65/65 unit tests con Vitest)
  - Escaneo de imagen con **Trivy** fijado por **commit SHA** (`aquasecurity/trivy-action@ed142fd...`, `v0.36.0`) para prevenir ataques *supply-chain* en tags flotantes.
- **Eliminados para evitar fallos/ruido en el fork:**
  - Jobs `deploy` y `preview-deploy` de Vercel (requieren `VERCEL_TOKEN`/`VERCEL_ORG_ID`/`VERCEL_PROJECT_ID`).
  - Job `release-please` (requiere `RELEASE_PLEASE_TOKEN` PAT dedicado).
  - `.github/dependabot.yml` (evita PRs automáticos no solicitados durante la evaluación).
- **Decisión de seguridad en Trivy (`exit-code: "0"`):**
  - La capa base de **Alpine 3.25.1** reporta **0 vulnerabilidades** HIGH/CRITICAL (gracias a `apk upgrade --no-cache` y la eliminación de `npm`/`npx`/`corepack` en `Dockerfile`).
  - Las dependencias npm congeladas en el `package.json` original (`next@16.3.5` y `sharp@0.35.4`) tienen actualmente **6 CVEs** (3 CRITICAL, 3 HIGH) parcheados en `next@16.4.1` / `sharp@0.35.5`.
  - Como las reglas del ejercicio prohíben modificar el código/dependencias de la aplicación, se mantuvo Trivy activo en modo **report-only** para conservar visibilidad en CI sin bloquear el despliegue de infraestructura.

---

## 2. Despliegue en Kubernetes (`deploy/k8s/`)

- **Imágenes inmutables por SHA:** cada commit en `main` construye y publica `ghcr.io/<owner>/snapshare:${GITHUB_SHA}` en GHCR con `GITHUB_TOKEN` (`packages: write`) y despliega en `eribert-snapshare` usando `KUBECONFIG_SNAPSHARE_B64`.
- **Zero-downtime:** `replicas: 2`, `RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`), `lifecycle.preStop: ["sleep", "5"]` para drenar conexiones mientras Traefik/kube-proxy actualizan Endpoints antes de `SIGTERM`, y `kubectl rollout status` en CI.
- **Separación de Probes:**
  - `startupProbe` y `readinessProbe` consultan `/api/health` (que ejecuta `redis.ping()` contra `srh`), retirando del tráfico cualquier pod sin conectividad a Redis.
  - `livenessProbe` consulta `/` para no reiniciar pods de Next.js en bucle ante un micro-corte de Redis/`srh`.
- **Resiliencia, secretos y seguridad:**
  - `UPSTASH_REDIS_REST_URL` y `UPSTASH_REDIS_REST_TOKEN` inyectados vía `secretKeyRef` desde `snapshare-redis`.
  - `topologySpreadConstraints` (`kubernetes.io/hostname`, `maxSkew: 1`, `ScheduleAnyway`) → verificado con 1 réplica en `worker-1` y 1 en `worker-2`.
  - `PodDisruptionBudget` (`minAvailable: 1`), `requests/limits` (`50m/128Mi` – `250m/256Mi`), `runAsNonRoot: true` (`1001`), `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`.
  - Ingress `traefik` exponiendo `http://snapshare.178.105.126.47.sslip.io`.
- **Nota sobre HTTP y Web Crypto:** la app encripta en el navegador con `crypto.subtle` (Web Crypto API), que navegadores modernos restringen a contextos seguros (`HTTPS` o `localhost`). En un entorno productivo real se habilitaría TLS automático (p. ej. `cert-manager` + Let's Encrypt / TLS termination en Ingress) y se revisaría el saneamiento de `X-Forwarded-For` en el proxy (documentado en `lib/secret-guard.ts`).
