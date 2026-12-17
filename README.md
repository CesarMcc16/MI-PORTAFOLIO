# 🎓 Portafolio Web — César Manuel Cardozo

> **Proyecto final** — *Programación Web Básica* (Aula Abierta)  
> **Entrega:** 22 de diciembre de 2026  
> **Repositorio:** https://github.com/CesarMcc16/mi-portafolio-personal  
> **Sitio live:** https://cesarmcc16.github.io/mi-portafolio-personal/

---

## 📋 Descripción

Portafolio web personal tipo CV desarrollado con **HTML5 semántico, CSS3 moderno y JavaScript vanilla**. Cumple los requisitos del taller evaluativo: estructura accesible, navegación por anclas, tabla de formación, video demo con transcripción, formulario GET de demostración y responsive design (375px).

**Proyectos destacados:**
1. **Sistema Login + API REST** (PHP/MySQL) — Proyecto principal, certificación Bookcam
2. **ENVIAPYTHON** (Python CLI) — Sistema de gestión de envíos con estadísticas
3. **Citas Médicas Frontend** (HTML/CSS/JS) — Dashboard consumiendo API REST

---

## 🛠 Stack Tecnológico

| Capa | Tecnologías |
|------|-------------|
| **HTML** | Semántico, accesible (ARIA, alt, labels, details/summary) |
| **CSS** | Custom Properties, Grid, Flexbox, clamp(), media queries, prefers-color-scheme, prefers-reduced-motion |
| **JS** | Fetch API, URLSearchParams, validación nativa, sin dependencias |
| **Media** | Video MP4/WebM, audio WAV, imágenes PNG/SVG |
| **Deploy** | GitHub Pages (sitio 100% estático) |

---

## 📁 Estructura del Proyecto

```
mi-portafolio-personal/
├── index.html          # Página principal (CV)
├── consulta.html       # Destino formulario GET
├── README.md           # Este archivo
├── LEEME.txt           # Nota de pruebas (requisito entrega)
├── estilos.css         # Hoja de estilos externa
├── img/
│   ├── login-poster.jpg       # Poster video demo Login
│   ├── envia1.png             # Capturas ENVIAPYTHON
│   ├── envia2.png
│   ├── envia3.png
│   ├── envia4.png
│   └── evidencia-citas-frontend.svg  # Dashboard citas médicas
└── media/
    ├── decision-diseno.wav    # Audio explicativo (placeholder)
    ├── video-api.mp4          # Video demo Sistema Login
    └── video-api.webm         # Video demo (WebM)
```

---

## 🚀 Cómo Ejecutar Localmente

### Opción A: Servidor local (recomendado)
```bash
# Clona el repo
git clone https://github.com/CesarMcc16/mi-portafolio-personal.git
cd mi-portafolio-personal

# Sirve con Python (puerto 8000)
python -m http.server 8000
# Abre http://localhost:8000/index.html
```

### Opción B: VS Code Live Server
1. Instala extensión **Live Server**
2. Clic derecho en `index.html` → **Open with Live Server**

### Opción C: Abrir directo (limitado)
```bash
# Solo abre index.html en navegador
# ⚠️ Algunas features (fetch, video) pueden fallar por CORS/política de archivo local
```

---

## 🌐 Despliegue en GitHub Pages (Automático)

Este proyecto está configurado para **deploy automático en GitHub Pages**:

### 1. Requisitos
- Repositorio **público** en GitHub
- Rama `main` con `index.html` en la raíz

### 2. Activar (solo una vez)
1. Ve a **Settings → Pages** en tu repo
2. **Source:** "Deploy from a branch"
3. **Branch:** `main` / `/(root)`
4. **Save**

### 3. Resultado
- Sitio disponible en: `https://<usuario>.github.io/<repo>/`
- Cada `push` a `main` actualiza el sitio automáticamente (1-2 min)

### 4. Verificar
- En Settings → Pages verás: **"Your site is live at https://cesarmcc16.github.io/mi-portafolio-personal/"**

---

## 🎯 Funcionalidades Implementadas

| Requisito | Implementación |
|-----------|----------------|
| HTML semántico | `header`, `nav`, `main`, `section`, `footer`, `article`, `figure`, `details` |
| Jerarquía headings | `h1` (1), `h2` (4), `h3` (3) |
| Navegación interna | 5 anclas en `<nav>` → `href="#id"` |
| Tabla formación | `<caption>`, `<th scope="col">`, 3 filas |
| Video demo | `<video controls poster>` + 2 fuentes (MP4/WebM) |
| Transcripción | `<details><summary>` accesible |
| Formulario GET | 2 `<select required>` + opción vacía → `consulta.html` |
| Página destino | Lee `URLSearchParams`, muestra labels legibles |
| Responsive 375px | CSS Grid auto-fill, clamp(), tabla scroll horizontal contenido |
| Modo oscuro | `@media (prefers-color-scheme: dark)` |
| Focus visible | Outline ámbar 3px global (`:focus-visible`) |
| Reducir movimiento | `@media (prefers-reduced-motion: reduce)` |

---

## 📝 Nota de Pruebas (LEEME.txt)

El archivo [`LEEME.txt`](LEEME.txt) incluye:
- Análisis de la petición GET (`?proyecto=login-api&tema=apis`)
- Explicación GET vs POST
- Checklist de pruebas realizadas
- Créditos y fuentes

---

## 🔗 Proyectos Externos Enlazados

| Proyecto | Repo | Tech |
|----------|------|------|
| **Sistema Login + API REST** | [login-proyecto-API](https://github.com/CesarMcc16/login-proyecto-API) | PHP, MySQL, JS |
| **ENVIAPYTHON** | [enviapython-cli](https://github.com/CesarMcc16/enviapython-cli) | Python CLI |
| **Citas Médicas Frontend** | [citas-medicas-frontend](https://github.com/CesarMcc16/citas-medicas-frontend) | HTML, CSS, JS |

---

## 👨‍💻 Autor

**César Manuel Cardozo**  
🎓 Estudiante Desarrollo de Software — CENSA  
📍 Medellín, Colombia  

- **GitHub:** [@CesarMcc16](https://github.com/CesarMcc16)
- **Portafolio:** https://cesarmcc16.github.io/mi-portafolio-personal/

---

## 📄 Licencia

MIT — Libre para usar, modificar y aprender.  
*Proyecto educativo — Programación Web Básica, Aula Abierta.*