# KitchenHQ — Gestión Inteligente de Cocina

App de gestión profesional para cocinas y restaurantes. Diseño **Modern Industrial** orientado a chefs, jefes de cocina y equipos de sala.

## 📺 Módulos / Pantallas

| Archivo | Módulo | Descripción |
|---|---|---|
| `dashboard.html` | Dashboard Principal | Métricas en tiempo real del servicio en curso |
| `menu-hub.html` | Menú Hub | Hub central de navegación principal |
| `inventario.html` | Control de Inventario | Niveles de stock, alertas y gestión de productos |
| `recetas.html` | Gestión de Recetas | Listado de escandallos activos con márgenes |
| `receta-detalle.html` | Detalle de Receta | Escandallo completo: ingredientes, coste, pasos y APPCC |
| `produccion.html` | Dashboard de Producción | Tareas del día y mise en place del equipo |
| `mermas.html` | Gestión de Mermas | Registro de desperdicios y ajuste de coste real |
| `appcc.html` | Seguridad APPCC | Temperaturas, limpieza y etiquetado de caducidad |
| `proveedores.html` | Proveedores | Directorio de proveedores y condiciones comerciales |
| `ordenes-compra.html` | Órdenes de Compra | Generación de pedidos y recepción de mercancía |
| `ingenieria-menu.html` | Ingeniería de Menú | Análisis Stars & Dogs: popularidad vs. rentabilidad |
| `informes.html` | Informes y Analítica | Reportes de gasto, food cost y cierre de inventario |
| `staff.html` | Gestión de Staff | Horarios, roles y asignación de tareas |

## 🎨 Sistema de Diseño

- **Estilo:** Modern Industrial — utilidad + precisión SaaS
- **Fuentes:** Inter (cuerpo) + Space Grotesk (datos y etiquetas)
- **Color primario:** `#162839` (Deep Charcoal)
- **Color de acción:** `#944a00` / naranja (CTAs y alertas)
- **Color positivo:** `#3fba9d` (teal — confirmaciones, tendencias)
- **Framework CSS:** Tailwind CDN (sin build step)

Ver `DESIGN.md` para el sistema de diseño completo.

## 🚀 Ver en local

No necesitas instalación. Abre cualquier `.html` directamente en el navegador:

```bash
# Opción 1: directamente
open dashboard.html

# Opción 2: con servidor local (recomendado)
npx serve .
# → http://localhost:3000
```

## 🌐 Deploy en GitHub Pages

1. Sube este repo a GitHub
2. Ve a **Settings → Pages → Deploy from branch `main`**
3. Tu app estará en: `https://TU_USUARIO.github.io/kitchenhq/`
4. La página de entrada será `menu-hub.html` (hub de navegación)

## 📋 Roadmap — Próximos pasos

- [ ] Migrar a React + Vite
- [ ] Conectar base de datos con Supabase
- [ ] Autenticación por roles (Chef / Admin / Staff)
- [ ] Deploy en Vercel con CI/CD automático desde GitHub

## 🛠️ Stack objetivo (v2)

```
Frontend:  React + Vite + Tailwind
Backend:   Supabase (PostgreSQL + Auth + Realtime)
Deploy:    Vercel (auto-deploy desde GitHub)
```
