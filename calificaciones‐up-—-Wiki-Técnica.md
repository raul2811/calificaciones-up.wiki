
# 📚 calificaciones-up — Wiki Técnica

## 🧠 Descripción General

**calificaciones-up** es una plataforma académica diseñada para consultar y analizar información académica universitaria mediante scraping estructurado y arquitectura moderna.

---

# 🏗 Arquitectura — Modelo C4

## Nivel 1 — Contexto

```text
Usuario
   │
   ▼
calificaciones-up
   │
   ▼
Sistema Académico Externo
```

---

## Nivel 2 — Contenedores

```text
Usuario
   │
   ▼
Frontend (Next.js)
   │
   ▼
Backend API (Rust)
   │
   ▼
Sistema Académico HTML
```

---

## Nivel 3 — Componentes Backend

```text
Presentation (Axum Routes)
        │
        ▼
Application (Use Cases)
        │
        ▼
Domain (Business Logic)
        │
        ▼
Infrastructure (Parser / HTTP)
```

---

# 🚀 Quick Start

## Clonar repositorio

```bash
git clone https://github.com/raul2811/calificaciones-up.git
cd calificaciones-up
```

## Docker

```bash
docker compose up --build
```

Acceso:

http://localhost:3000

---

# 📦 Estructura

```text
apps/
├── api/
├── web/
```

---

# 🧪 Testing

```bash
cargo test
cargo clippy
cargo fmt
```

---

# 🔐 Seguridad

- Variables .env
- Sanitización HTML
- Dependabot activo

---

# 📊 Roadmap

[ ] Autenticación  
[ ] Dashboard  
[ ] PostgreSQL  
[ ] Métricas  
