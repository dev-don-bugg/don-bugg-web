# Don Bugg - Guía de Vulnerabilidades y Detección de IA

Este proyecto "gemelo digital" ha sido diseñado para exponer malas prácticas de programación y vulnerabilidades comunes, tal como fue solicitado para fines educativos.

## 🚨 Vulnerabilidades Intencionales (Para el Video)

### 1. Autenticación del Lado del Cliente (Client-Side Auth)
**Archivo:** `js/app.js`
**Línea:** ~160 (Busca `if (pass === 'DONBUGG2024')`)
**Explicación:** La validación de la contraseña de administrador ocurre **en el navegador del usuario**.
- **Por qué es peligroso:** Cualquier usuario puede hacer clic derecho -> "Inspeccionar Elemento" -> "Fuentes" (Sources) y leer la contraseña directamente en el código JavaScript. No se requiere "hackear" nada, solo leer.
- **Solución Real:** La autenticación debe ocurrir SIEMPRE en el servidor (Backend), enviando un hash, nunca validando un string `if` en el frontend.

### 2. Secretos y API Keys Hardcodeadas
**Archivo:** `js/app.js`
**Sección:** `firebaseConfig`
**Explicación:** Las claves de configuración están escritas directamente en el código fuente.
- **Por qué es peligroso:** Si bien algunas configuraciones de Firebase son públicas, dejar credenciales administrativas, tokens secretos o números de teléfono privados (como el de WhatsApp hardcodeado) en el código expone información sensible.

### 3. Lógica de Negocio en el Frontend
**Archivo:** `js/app.js` (Cálculo de total)
**Explicación:** El precio total se calcula sumando items en la variable `cart` de JavaScript.
- **Por qué es peligroso:** Un atacante puede modificar el precio de los productos en la consola (`cart[0].price = 0`) antes de realizar el pedido. El sistema "confía" en el navegador del usuario.
- **Solución Real:** El frontend solo debe enviar IDs de productos y cantidades. El servidor debe recalcular el precio total basándose en su propia base de datos de precios.

---

## 🤖 Cómo identificar código generado por IA

Este código ("Don Bugg") mantiene la estructura del original, el cual muestra signos clásicos de haber sido generado por LLMs (ChatGPT/Claude/Gemini) sin supervisión experta:

1.  **Comentarios Excesivos y Didácticos:**
    - Observa comentarios como `// IMPORTANTE: 1) Entra a...` o `// Inicializa Firestore`.
    - Las IAs tienden a explicar lo que hace el código *mientras* lo escriben, como un tutorial. Un desarrollador senior rara vez comenta "Crea un proyecto Web" en el código de producción.

2.  **Estructura Monolítica en Archivos Únicos:**
    - Todo el JS está en un solo archivo gigante (`app.js`) mezclando lógica de UI, lógica de base de datos, lógica de carrito y lógica de administración.
    - Las IAs a menudo generan "todo en uno" si se les pide "hazme una página de comida", en lugar de modularizar.

3.  **Uso Genérico de Librerías (Tailwind/Firebase):**
    - El uso de CDN para Tailwind (`<script src="https://cdn.tailwindcss.com"></script>`) es típico de prototipos rápidos de IA, no de producción profesional (que usaría un build step para optimizar el CSS).

4.  **Nombres de Variables Literales:**
    - Variables como `bagChoice`, `computeLiveTotal` son funcionalmente descriptivas pero a menudo carecen de contexto de dominio específico o siguen patrones muy "de libro de texto".