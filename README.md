# 🛡️ Write-ups de Pentesting — zzZ0day

Colección de write-ups de máquinas de hacking resueltas en **entornos de laboratorio autorizados** (DockerLabs, etc.). Documentados paso a paso, con el *cómo* y el *por qué* de cada técnica.

> ⚠️ **Aviso legal / ético:** todo el contenido de este repositorio se realiza sobre laboratorios de práctica legales y con permiso explícito. El objetivo es formativo (hacking ético / seguridad defensiva). No apliques estas técnicas sobre sistemas que no te pertenezcan o para los que no tengas autorización escrita.

---

## 📂 Write-ups

| Máquina | Plataforma | Dificultad | Técnicas clave | Write-up |
|---|---|---|---|---|
| **BaluJump** | DockerLabs | Medio | SSTI (Jinja2) · RCE · fuga de credenciales · privesc por grupo `docker` | [📄 PDF](./BaluJump%20Write-up.pdf) |
| **Toctou** | DockerLabs | Medio | File upload · race condition (TOCTOU) · polyglot PHP · reverse shell · PATH hijacking (cron) | [📄 PDF](./Toctou%20Write-up.pdf) |

---

## 🧰 Herramientas y conceptos que vas a ver

- **Reconocimiento:** `nmap`, `gobuster`
- **Explotación web:** SSTI en Jinja2/Flask → RCE · subida de archivos con race condition (TOCTOU) y polyglot PHP
- **Post-explotación:** fuga de secretos vía variables de entorno, reverse shells
- **Escalada de privilegios:** abuso del grupo `docker`, secuestro de `$PATH` en cron de root

---

## 👤 Autor

**zzZ0day** — aprendiendo y documentando ciberseguridad ofensiva.

Cada write-up incluye capturas propias (con mi handle en los payloads) como prueba de autoría. Si ves mi alias en el payload de la captura, lo hice yo 😉
