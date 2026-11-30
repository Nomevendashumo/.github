# Reglas para agentes · Repo `.github` de la organización

## Reglas comunes del ecosistema No Me Vendas Humo

Estas reglas valen para todo asistente de IA (Claude, Gemini, Copilot, Codex) y para quien contribuya en cualquier repo de la organización `Nomevendashumo`. Si una regla propia de este repo es más estricta, gana la del repo.

- **Quién orquesta**: el ecosistema se coordina desde el proyecto de Claude «Nomevendashumo». La fuente de verdad es el documento maestro y la tabla viva de proyectos. Al terminar, actualiza la tabla viva.
- **Flujo de código**: rama feature → PR a `dev` → `dev` se despliega a Desarrollo → `main` a Preproducción → release con aprobación manual a Producción. **Nunca hagas push ni PR directo a `main`.** Todo cambio, venga de la herramienta que venga, entra por PR a `dev`.
- **Entornos**: cada entorno (Desarrollo, Preproducción, Producción) usa su propia base de datos.
- **Cuentas**: el despliegue (Firebase/GCP) va con `contacto@nomevendashumo.com`, nunca con el Gmail personal.
- **CI**: GitHub Actions tiene cuota gratis limitada. Cuida los minutos: los workflows pesados solo en `main` o de forma semanal. Cloud Build es el respaldo.
- **Aprobación de Daniel**: pide su visto bueno antes de gastar dinero, comprar dominios o tocar producción. Daniel aprueba los PR y los despliegues a producción; no fusiones tú tu propio PR.
- **Secretos**: nunca pegues claves, tokens ni credenciales en chats, commits, issues o PR. Van en variables de entorno o en el gestor de secretos.
- **Prioridad de proyectos**: 1) plataforma común (CI, cuentas, facturación), 2) web y Vitrina, 3) Shalom, 4) GitAudit. Plumazo, Nexo y Temple están **congelados** salvo que Daniel diga otra cosa.
- **Antes de cambiar algo**, revisa los documentos del proyecto (documento maestro y diseño de entornos).
- **Idioma**: español, en frases cortas y claras.
