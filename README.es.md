<h1 align="center">Juan Cordero</h1>
<p align="center">
  <b>Ingeniero Full-Stack · Next.js · React Native · IA</b><br/>
  Construyendo SaaS en producción desde Madrid
</p>

<p align="center">
  <a href="mailto:jcorderop@hotmail.es">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/juancorderopascual/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <img src="https://img.shields.io/badge/Abierto_a_oportunidades-2EA44F?style=flat-square&logo=github&logoColor=white" alt="Abierto a oportunidades"/>
</p>

---

### Sobre mí

Llevo un par de años haciendo SaaS de principio a fin: base de datos, backend, web, móvil y despliegue. Casi todos son multitenant con pagos y tiempo real, así que paso mucho tiempo entre webhooks de Stripe, migraciones, permisos por rol y toda esa parte poco glamurosa que es la que termina decidiendo si un producto aguanta en producción o no. La mayoría aguanta, y hay clientes pagando que los usan hoy.

Ahora mismo casi toda mi curiosidad va a IA aplicada, sobre todo modelos visión-lenguaje y agentes de voz. Busco un equipo donde lo que se construye llegue de verdad a usuarios y donde se cuide la calidad.

Llegué a la programación a través de los videojuegos. Llevo programando en Java para servidores de Minecraft desde los quince años — SurvivalCore (el core de gameplay), VelocityCore (la capa de red sobre el proxy), VP-API (la API interna que comparten todos los plugins), VP-Sentinel (anticheat), VP-DupeGuard (antidupe), VP-Staff (herramientas de moderación). Ahí es donde aprendí a construir y mantener software de verdad, antes de que fuera mi trabajo.

---

### Qué construyo

- **Editor de WordPress con IA** — un SaaS donde el usuario edita su WordPress hablando con un agente de IA. Habla Elementor y Gutenberg nativamente, crea, duplica y reorganiza páginas, edita posts/CPTs/WooCommerce/menús, gestiona SEO (Yoast y Rank Math) y la biblioteca de medios. El agente corre sobre el Vercel AI SDK con enrutado multiproveedor entre Claude, GPT-5 y Gemini, y expone unas cuarenta tools contra una capa REST de WordPress endurecida. Incluye un servidor MCP propio, un autoparser que aprende patrones de plantillas a partir de páginas existentes para que la IA pueda replicarlos en otras nuevas, generación de imágenes con reemplazo automático, diffs visuales por screenshots para verificar cambios, timeline de cambios por página con undo agrupado y evals del agente para detectar regresiones en flujos Elementor, Gutenberg, FSE y estilos globales.

- **SaaS de contenido SEO multi-LLM** — genera artículos optimizados para SEO enrutando entre OpenAI, GPT-5, Gemini, DeepSeek y OpenRouter, con generación de imágenes vía DALL-E 3 y publicación con un clic en WordPress a través de Rank Math. Multitenant con 2FA TOTP, packs de créditos con Stripe, importación masiva por CSV, control de acceso por rol y frontend PWA.

- **Plataforma 3D de descubrimiento de artistas** — una plataforma estilo A&R para artistas emergentes construida alrededor de cuatro zonas 3D temáticas con React Three Fiber, Three.js y Drei, escenas GLB animadas con Framer Motion, un quiz de identidad que genera un plan estratégico a doce meses y un backend Express 5 + Better Auth + PostgreSQL/Drizzle. Monorepo pnpm desplegado en Dokploy.

- **Webapp de descubrimiento local** — un producto propio que estoy construyendo para que los pequeños negocios cerca de donde vivo puedan darse a conocer online: un directorio en la línea de Yelp o TripAdvisor pero enfocado a economía de proximidad. Next.js 16 con App Router, TypeScript, Tailwind v4 + shadcn/ui, PostgreSQL con PostGIS para la geo-búsqueda, Drizzle ORM, Better Auth con organizations, tRPC v11 y TanStack Query, Leaflet/OpenStreetMap para los mapas interactivos y páginas con ISR para SEO. En producción en [localizate.online](https://localizate.online).

- **SaaS de fichaje horario con asistente de voz** — construido para cumplir el RD-ley 8/2019: entrada/salida con geolocalización opcional, ausencias, horarios configurables, jerarquía de roles (empleado, manager, admin, superadmin), flujo de solicitudes de corrección, retención legal de cuatro años y cifrado AES-256-GCM de datos sensibles. Monorepo con Turborepo, API NestJS + Prisma + PostgreSQL, web Next.js 15 + Better Auth y app móvil con Expo. Un microservicio FastAPI aparte se enchufa a los atajos de Siri y usa function calling de OpenAI para que un empleado pueda fichar o consultar sus horas por voz.

- **SaaS multitenant para hostelería** — gestión de mesas, reservas, planos de planta dinámicos, notificaciones push y widget iframe para el cliente final. Suscripciones con Stripe y funcionalidades capadas por plan, autenticación dual para staff (web + app Expo) y cliente final, y panel admin que se ocupa de facturación, dunning y bloqueo de acceso cuando expira la suscripción.

- **Módulos personalizados de Odoo** — módulos en producción para Odoo 18 (con migraciones estructuradas desde versiones anteriores) que cubren flujos especializados de inventario y venta para retail de dispositivos móviles: catálogo de marcas, modelos y gamas, matrices de capacidad/color/estado, nombres automáticos de producto con prevención de duplicados, integración con el pipeline estándar de compra, venta y stock, además de scripts de migración propios y batería de tests.

- **Plataformas inmobiliarias, de alquiler y B2B** — portales de listados, embudos de leads, un marketplace inmobiliario, CRMs ligeros, motores de cotización, hubs de talento, generadores de etiquetas ZPL y portales de cliente automatizados con email y flujos documentales.

- **Visión por computador con modelos visión-lenguaje** — pipeline de detección de anomalías sobre vídeo con Qwen2.5-VL sobre Ollama. Análisis frame a frame muestreado, clasificación por severidad, exportación a JSON e interfaz Streamlit para que operadores no técnicos lancen análisis y revisen resultados.

---

### Stack técnico

**Frontend**
![Next.js](https://img.shields.io/badge/Next.js_16-000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000?style=flat-square&logo=shadcnui&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000?style=flat-square&logo=threedotjs&logoColor=white)
![React Three Fiber](https://img.shields.io/badge/React_Three_Fiber-000?style=flat-square&logo=react&logoColor=white)

**Backend / Datos**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo_18-714B67?style=flat-square&logo=odoo&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?style=flat-square&logo=express)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-FF4438?style=flat-square)
![Better Auth](https://img.shields.io/badge/Better_Auth-000?style=flat-square)
![NextAuth](https://img.shields.io/badge/NextAuth-000?style=flat-square&logo=nextdotjs)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)

**Móvil**
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo)
![React Native](https://img.shields.io/badge/React_Native-149ECA?style=flat-square&logo=react&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

**IA / Python**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-000?style=flat-square&logo=vercel&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6A1B9A?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000?style=flat-square&logo=ollama&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000?style=flat-square)
![GPT-OSS 120B](https://img.shields.io/badge/GPT--OSS_120B-412991?style=flat-square)
![Qwen2.5-VL](https://img.shields.io/badge/Qwen2.5--VL-6A1B9A?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-1B1B1B?style=flat-square)

**DevOps & Observabilidad**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat-square&logo=turborepo&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?style=flat-square&logo=gitea&logoColor=white)
![Gitea Actions](https://img.shields.io/badge/Gitea_Actions-609926?style=flat-square&logo=gitea&logoColor=white)
![Dokploy](https://img.shields.io/badge/Dokploy-0F1117?style=flat-square)
![GlitchTip](https://img.shields.io/badge/GlitchTip-7C3AED?style=flat-square)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)

---

### Cómo trabajo

Tengo manías con algunas cosas: una sola implementación por funcionalidad, errores que se muestran en lugar de esconderse, y la parte poco glamurosa — autenticación, facturación, webhooks, migraciones — tratada con el mismo cuidado que la parte visible. Me manejo en inglés y español.

---

### Estadísticas

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Jcorderop02&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&locale=es" alt="stats" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jcorderop02&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&locale=es" alt="lenguajes" height="165"/>
</p>

<p align="center">
  <i>La mayor parte de lo que construyo es trabajo privado de cliente. Con el tiempo quiero aportar más a la comunidad open source, compartiendo aquello que voy aprendiendo y que creo que puede ayudar de verdad a otras personas.</i>
</p>

<p align="center">
  <sub><a href="README.md">English version</a></sub>
</p>
