<div align="center">

# Hola, soy Julio Rodríguez 👋

### Ingeniero en Computación · Backend (Python · SQL) & Automatización con IA (n8n)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/julio-rodriguez-56797038b/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juliocesar.rb2004@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yuli0Cesar)

</div>

---

### 👨‍💻 Sobre mí

Soy **Ingeniero en Computación** (Universidad José Antonio Páez) enfocado en el desarrollo **Backend con Python**, diseño de **bases de datos relacionales (SQL)** y **automatización de procesos comerciales con Agentes de IA (n8n)**.

He trabajado de forma independiente diseñando y construyendo sistemas comerciales y plataformas SaaS de extremo a extremo, cuidando la arquitectura, las reglas de negocio, la seguridad entre servicios y las pruebas automatizadas. Me mantengo **en constante aprendizaje** y con alta capacidad de adaptación para asumir cualquier reto técnico, combinando fundamentos sólidos de ingeniería con desarrollo moderno asistido por IA.

---

### 🛠️ Stack Tecnológico

**Principales (Core):**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/REST_APIs-1D5B79?style=flat-square" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

**Secundarias / Utilizadas en proyectos:**
<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-404D59?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA" />
</p>

---

### 🚀 Proyectos Destacados

#### 1. Sistema de Ventas Conversacionales con IA, POS y Facturación — *Helados Cali C.A.*
> **Implementación Comercial Real · Trabajo de Grado (2026)**
> `Python` · `Flask` · `PostgreSQL` · `SQLite` · `n8n` · `AI Agents` · `WhatsApp` · `Node.js / Express`

Ecosistema comercial híbrido que automatiza la atención y toma de pedidos por WhatsApp y centraliza la operación en tienda:
- **Panel Administrativo y POS en Python/Flask:** punto de venta, apertura/cierre de caja, inventario con Kardex, facturación fiscal, notas de crédito, reportes y sincronización automática de la tasa oficial **BCV (USD/VES)** con caché y respaldo ante fallos.
- **Automatización con Agentes de IA (n8n + WhatsApp):** flujos conversacionales conectados a un microservicio REST con respuestas JSON minimalistas optimizadas para reducir el consumo de tokens.
- **Carrito conversacional persistente en PostgreSQL:** modelado como máquina de estados con recuperación de carritos abandonados, validación de stock e idempotencia al confirmar pedidos.
- **Handoff humano, seguridad y pruebas:** transferencia bot-a-humano en tiempo real, rate limiting, control de roles (**RBAC**), API keys con comparación en tiempo constante, CSRF y **+130 pruebas automatizadas**.

<table>
  <tr>
    <td width="50%">
      <img src="./assets/helados_dashboard.png" alt="Helados Cali - Centro de Gestión de Pedidos" />
      <p align="center"><sub><b>Panel Administrativo:</b> métricas, pedidos, roles y accesos rápidos</sub></p>
    </td>
    <td width="50%">
      <img src="./assets/helados_pos.png" alt="Helados Cali - Punto de Venta POS y Facturación BCV" />
      <p align="center"><sub><b>Módulo POS &amp; Facturación:</b> venta detal/mayor, tasa BCV, IVA y múltiples métodos de pago</sub></p>
    </td>
  </tr>
</table>

---

#### 2. TallerPOS — Plataforma POS SaaS Multi-Tenant para Tiendas y Talleres de Reparación
> **Producto SaaS Independiente (2026)** · *(Repositorio privado comercial)*
> `PostgreSQL (RLS)` · `Prisma` · `Node.js` · `TypeScript` · `Fastify` · `React` · `Vite (PWA)`

Plataforma SaaS diseñada para tiendas de venta y reparación de dispositivos electrónicos (celulares, laptops, tablets, consolas):
- **Arquitectura multi-tenant segura:** aislamiento estricto de datos por tienda mediante **PostgreSQL Row-Level Security (RLS)**, permisos por rol y bloqueos transaccionales (*advisory locks*).
- **Punto de venta con modo offline-first (PWA):** ventas sin conexión a internet, códigos de barras, impuestos configurables, pagos divididos, devoluciones, caja, gastos, apartados y tarjetas de regalo.
- **Gestión integral de reparaciones:** tickets, diagnósticos, presupuestos con evidencia fotográfica y firma, **portal público con QR** para aprobación remota del cliente y reservas online.
- **Trazabilidad y QA:** inventario por **IMEI / número de serie**, compra y restauración de equipos usados con cálculo de márgenes, reloj de asistencia por PIN y suite de pruebas automatizadas (BD, API y E2E).

<table>
  <tr>
    <td width="50%">
      <img src="./assets/tallerpos_panel.png" alt="TallerPOS - Panel del día" />
      <p align="center"><sub><b>Panel del Día:</b> ventas netas, caja, reparaciones listas/atrasadas, citas y alertas de stock</sub></p>
    </td>
    <td width="50%">
      <img src="./assets/tallerpos_reparaciones.png" alt="TallerPOS - Tablero de Reparaciones" />
      <p align="center"><sub><b>Tablero de Reparaciones:</b> estados, presupuestos, aprobaciones y fechas prometidas</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="./assets/tallerpos_pos.png" alt="TallerPOS - Punto de Venta Offline-First" width="82%" />
      <p align="center"><sub><b>Punto de Venta (POS):</b> búsqueda por SKU/IMEI, tarjetas de regalo y operación offline-first</sub></p>
    </td>
  </tr>
</table>

---

#### 3. Software de Gestión de Inventario para la Industria de Pinturas
> **Proyecto Académico · Desarrollador Backend (2025)** · `Python` · `MySQL` · `POO` · `CRUD`

- Diseño e implementación integral del backend en **Python** aplicando Programación Orientada a Objetos (POO) y operaciones **CRUD** sobre **MySQL** para el control de existencias y movimientos de inventario.

---

### 📫 Contacto

Abierto a oportunidades como **Desarrollador Backend (Python · SQL)**, **Ingeniero de Software Junior** o **Especialista en Automatización con IA (n8n)** — en modalidad **remota, híbrida o presencial**.

- **LinkedIn:** [linkedin.com/in/julio-rodriguez-56797038b](https://www.linkedin.com/in/julio-rodriguez-56797038b/)
- **Correo:** [juliocesar.rb2004@gmail.com](mailto:juliocesar.rb2004@gmail.com)
