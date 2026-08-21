# AGENTS.md — Alojamiento Sol Termal

## Qué es este proyecto

Sitio web para **Alojamiento Sol Termal**, un emprendimiento familiar de alojamiento turístico en Chajarí, Entre Ríos (Argentina), a pasos del Parque Termal. El negocio venía en caída y los dueños (un matrimonio) quieren reflotarlo con una web profesional que atraiga consultas y reservas directas.

Estado actual: **prototipo v1** (maqueta estática HTML/CSS) publicado como validación con el cliente. Aún NO es el sitio final.

Contexto completo de origen (diagnóstico, formulario, insights): ver `docs/Qwen_contexto_1ra_charla.md`.

## Datos clave del negocio

- **Nombre:** Alojamiento Sol Termal
- **Frase identificadora:** "Confort y tranquilidad"
- **Capacidad:** 3 departamentos — 1 para 2 personas + 2 para hasta 6 personas
- **Diferenciales:** ubicación privilegiada (cerca de termas y del centro) + atención familiar/personalizada
- **Público objetivo:** familias, parejas, adultos mayores, grupos pequeños, trabajadores/viajeros de paso, turistas de Uruguay y Brasil
- **Disponibilidad:** todo el año
- **Canal principal:** WhatsApp directo (no muestran precios públicos — se consultan por privado)
- **Preocupación del cliente:** llegar a nuevos clientes a través de la web y concretar la reserva

## Decisiones ya tomadas

1. **WhatsApp es el rey** — cada pantalla/CTA debe llevar a un chat de WhatsApp pre-llenado según el departamento. Nunca mostrar precios.
2. **Mobile first** — la mayoría de turistas busca desde el celular.
3. **Prototipo en HTML/CSS estático** — elegido en vez de Figma para validar con el cliente rápido. Puede ser la base del sitio final.
4. **Stack final NO definido** — se decide después de la reunión de aprobación con el cliente, según necesidades reales (reservas, formularios, multilenguaje URU/BR). No proponer React/Vite sin motivo: un sitio estático probablemente alcance.
5. **SEO es crítico** — su mayor preocupación es captar clientes nuevos. Búsquedas objetivo: "alojamiento en Termas de Chajarí", "dónde dormir cerca de las termas". Complementar con Google Business Profile.

## Acuerdos comerciales

### Estado actual
- [ ] Propuesta formal enviada al cliente
- [ ] Presupuesto acordado
- [ ] Seña/anticipo cobrado
- [ ] Proyecto en curso
- [ ] Entregado

### Estructura del presupuesto
- **Propuesta base (obligatoria):**
  - Diseño y desarrollo de sitio web responsive (basado en prototipo v1)
  - Optimización para celulares (mobile first)
  - SEO básico (schema.org LodgingBusiness + alta/optimización Google Business Profile)
  - Integración con WhatsApp (links pre-llenados por tipo de departamento)
  - Integración con redes sociales existentes (Facebook, Instagram)
  - Configuración de medición (GA4 + eventos de click en WhatsApp)
  - Capacitación básica de uso
  - X rondas de revisión incluidas sobre la v1

- **Servicios adicionales recomendados (opcionales):**
  - Producción fotográfica profesional de interiores y exteriores: $X
  - Rediseño de logo profesional: $X
  - Traducción al portugués (para turistas de Brasil): $X
  - Sistema de reservas online (si más adelante lo necesitan): $X

### Referencia de mercado (Argentina 2026) y estrategia de pricing
Rangos de mercado actuales para un sitio institucional chico (3-4 secciones, estático):
- Landing page simple (freelance junior): $150.000 – $250.000 ARS
- Landing page (freelance experimentado): $250.000 – $400.000 ARS
- Sitio institucional básico (hasta 5 páginas): $300.000 – $800.000 ARS (USD 250 – 1.500)
- Diseño web para hoteles/turismo con motor de reservas: desde USD 600

Para Sol Termal (institucional estático + SEO local + GA4 + WhatsApp): el encaje natural es el rango bajo-medio del institucional, con valor agregado por el copy estratégico y la medición.

Servicios adicionales (opcionales):
- Producción fotográfica profesional (1 jornada): $120.000 – $200.000 ARS
- Rediseño de logo profesional: $80.000 – $150.000 ARS
- Versión portugués (para turistas de Brasil): $150.000 – $250.000 ARS

Mantenimiento mensual mercado: $30.000 – $50.000 ARS para sitios chicos.

**Estrategia de pricing (price anchoring):**
Presentar 2 o 3 opciones al cliente para que tienda a elegir la del medio:
- **Opción A — Base:** solo desarrollo web ($X)
- **Opción B — Recomendada:** desarrollo + producción fotográfica ($X + $Y)
- **Opción C — Completa:** desarrollo + fotos + rediseño de logo ($X + $Y + $Z)

Esto protege el margen y le da al cliente sensación de elección sin que pierda el foco del valor principal (la web).

### Forma de pago
- 50% al inicio (tras firma del acuerdo)
- 50% contra entrega final (antes de quitar noindex y publicar)

### Qué NO incluye (importante para evitar scope creep)
- Hosting y dominio (se especifica si los paga el cliente o se incluyen en mantenimiento)
- Producción de contenido (textos, fotos, videos) salvo que se contrate como adicional
- Gestión de redes sociales
- Publicidad paga (Meta Ads, Google Ads) — solo se configuran UTMs para medirla
- Cambios posteriores al lanzamiento fuera del mantenimiento

### Mantenimiento post-lanzamiento
- **Modalidad:** abono mensual fijo
- **Incluye:**
  - Hosting y dominio (si aplica)
  - Hasta X cambios menores por mes (textos, fotos, teléfonos)
  - Soporte ante problemas técnicos
  - Plazo de respuesta: 48-72hs hábiles
- **NO incluye (se presupuesta aparte):**
  - Nuevas secciones o funcionalidades
  - Rediseños estructurales
  - Integraciones nuevas (ej: sistema de reservas, pagos online)
  - Producción de contenido adicional

### Política de cambios
- **Cambio menor:** modificación de texto, reemplazo de foto, actualización de dato de contacto. Incluido en mantenimiento.
- **Cambio grande:** agregar sección, modificar estructura, nueva funcionalidad. Se presupuesta aparte.

## Estructura del código (prototipo v1)

- `index.html` — sitio completo en un solo archivo (HTML + CSS inline), responsive.
- `img/` — fotos reales del cliente sacadas de su Facebook:
  - `logo.jpg` — logo Sol Termal
  - `termas1.jpg` — hero (Parque Termal, puente)
  - `termas2.jpg` / `termas3.jpg` — entorno / pileta termal
  - `hab_parejas.jpg` / `hab_parejas2.jpg` — tarjeta 2 pax + detalle habitación con A/C
  - `depto_familia.jpg` / `depto_cocina.jpg` / `depto_collage.jpg` — tarjeta 6 pax + galería
  - `bano.jpg` — baño privado

Secciones de la Home: header sticky · hero fullscreen · bienvenida (4 features) · 2 tarjetas de departamentos · galería · ubicación con distancias · footer · botón WhatsApp flotante con animación.

## Datos de contacto (ya reales en el código)

- WhatsApp: `5493456593693` (5 lugares: hero, tarjeta 2 pax, tarjeta 6 pax, footer, botón flotante)
- Teléfono: `(03456) 593-693`
- Facebook: `https://www.facebook.com/profile.php?id=61575244192260`
- Instagram: `https://www.instagram.com/sol.termal/`

## Pendientes

### Bloqueantes del cliente (sin esto no se puede lanzar)
- [ ] Confirmar distancias REALES de ubicación
- [ ] Proveer textos definitivos de cada sección (copy final aprobado)
- [ ] Coordinar fecha para sesión fotográfica (producción propia)
- [ ] Aprobar rediseño de logo (o proveer logo profesional externo)
- [ ] Dar acceso/permisos para optimizar Google Business Profile
- [ ] Confirmar número de WhatsApp definitivo
- [ ] Confirmar si se activa o no la versión en portugués

### Pendientes técnicos (míos)
- [ ] Definir stack final tras reunión con cliente
- [ ] Configurar eventos GA4 en botones de WhatsApp (al aprobar la web)
- [ ] Armar estructura UTM para ads de FB/IG
- [ ] Implementar schema.org LodgingBusiness en la web final
- [ ] Optimizar Google Business Profile
- [ ] Configurar Google Search Console y enviar sitemap al quitar noindex
- [ ] Quitar meta noindex solo tras aprobar y cobrar
- [ ] Testear en celulares reales (iOS + Android)
- [ ] Testear todos los links de WhatsApp con mensajes pre-llenados

### Producción fotográfica y logo
**Fotos:** Producción propia (no tercerizada). Se realizan con equipo de cámara/celular con lente gran angular, iluminación natural y edición posterior (incluyendo herramientas de IA para optimización). 
- Tiempo estimado: 3-4 horas en locación + 2-3 horas de edición
- Resultado: calidad semi-profesional, suficiente para web y redes sociales
- **Modelo acordado:** [definir en reunión — incluido en base / adicional de $X]

**Logo:** Rediseño propio o mejora del logo actual (según complejidad).
- Si es simple (ajuste de tipografía, colores, limpieza): incluido en base
- Si requiere rediseño completo: adicional de $X
- **Modelo acordado:** [definir en reunión]

**Alternativa:** Si el cliente prefiere contratar un fotógrafo/diseñador externo, se descuenta del presupuesto y ellos proveen el material en calidad profesional antes del lanzamiento.

## Reglas del proyecto

- NO inventar datos del negocio (fechas, distancias, servicios) que no hayan sido confirmados por el cliente.
- NO mostrar precios públicos en ningún caso.
- Los textos son en español (variante rioplatense: "confort", "departamento", "consultá").
- WhatsApp links usan formato `https://wa.me/5493456593693?text=...` (pre-llenado por tipo de departamento).

## Estrategia de medición y SEO

**Filosofía:** el criterio es la conversión, no la velocidad ni el performance técnico. Se mide para demostrar resultado y optimizar marketing.

**3 KPI definidos (no más):**
1. **Tasa de conversión a WhatsApp** — `(clics en botón WA / visitas) × 100`. Mide si la web convence; el embudo termina en un click a `wa.me`. Se mide con GA4 (evento de click en botones).
2. **Costo por consulta efectiva (CAC)** — `inversión en ads / consultas recibidas`. Importa con la economía argentina: cuánto se pagó por cada consulta real. Requiere seguimiento con UTM en ads de FB/IG.
3. **Tasa de cierre** — `reservas / consultas × 100`. La reserva se cierra en WhatsApp (no en la web): se mide con registro manual del dueño. Mide calidad del lead y retorno real.

**SEO browser + IA:**
- Browser: schema.org `LodgingBusiness`, Google Business Profile (más importante que GSC para negocio local), búsquedas objetivo "alojamiento en Termas de Chajarí" / "dónde dormir cerca de las termas".
- IA: contenido semántico que las IAs puedan citar (descripciones claras, FAQ, datos estructurados).
- Se implementa en la web final, NO en el prototipo.

**noindex:** el prototipo lleva `<meta name="robots" content="noindex, nofollow">` (ya aplicado). No debe posicionar mientras no exista la web oficial, para no competir con ella.

**Regla:** en la etapa de prototipo NO se optimiza para indexación ni se miden KPI reales. El prototipo es solo validación visual con el cliente. La medición (GA4 + UTM) se configura al aprobar la web final.

**Reglas sobre el noindex:** se quita SOLO después de cumplir TODAS estas condiciones:
1. Cliente aprueba formalmente la web final (email o mensaje confirmado)
2. Se cobró el pago final (o hay acuerdo escrito de cobro inmediato)
3. Google Business Profile está actualizado y coherente con la web
4. Todos los datos están verificados (distancias, teléfono, WhatsApp)

Al quitarlo, el mismo día se debe:
- Enviar sitemap a Google Search Console
- Avisar al cliente que la web es pública
- Monitorear indexación durante la primera semana

Motivo: si se quita el noindex antes de aprobar/pagar, la web queda indexada y pública sin que el cliente haya cumplido su parte, perdiendo poder de negociación ante cualquier conflicto.

## Próximos pasos

- [ ] Reunión de presentación con el cliente (30-40 min, compartiendo pantalla o link de Pages).
- [ ] Confirmar distancias de Ubicación, textos definitivos y cualquier dato pendiente.
- [ ] Armar y enviar propuesta formal por escrito (alcance + presupuesto + mantenimiento) después de la reunión de aprobación.
- [ ] Al aprobar: definir stack final (estático probablemente suficiente; evaluar React/Vite solo si hay reservas/forms/multilenguaje).
- [ ] Configurar esquema de medición: eventos GA4 en botones de WhatsApp + estructura UTM para ads de FB/IG.
- [ ] SEO final: schema `LodgingBusiness`, Google Business Profile, contenido semántico para IAs.

## Checklist de lanzamiento (antes de quitar noindex)

### Contenido
- [ ] Fotos definitivas cargadas y optimizadas
- [ ] Textos finales aprobados por cliente
- [ ] Distancias reales confirmadas por cliente
- [ ] Logo definitivo en alta calidad
- [ ] Todos los links de WhatsApp probados (con mensajes pre-llenados)
- [ ] Teléfono, email y dirección verificados
- [ ] Links a redes sociales probados

### Técnicos
- [ ] GA4 configurado con eventos de click en botones WhatsApp
- [ ] Google Business Profile optimizado y linkeado
- [ ] Schema.org LodgingBusiness aplicado en la web final
- [ ] Test en celulares reales (iOS + Android)
- [ ] Test en distintos navegadores (Chrome, Safari, Firefox)
- [ ] Velocidad de carga verificada (PageSpeed Insights > 80 mobile)
- [ ] Meta tags OG (Open Graph) configurados para compartir en redes

### Comercial
- [ ] Cliente firma/email acepta propuesta final
- [ ] Se cobró el 50% inicial
- [ ] Se cobró el 50% final (o está acordado el cobro inmediato)
- [ ] Mantenimiento post-lanzamiento acordado (alcance y abono)

### Post-lanzamiento (mismo día)
- [ ] Quitar meta noindex
- [ ] Enviar sitemap a Google Search Console
- [ ] Avisar al cliente que la web ya es pública
- [ ] Compartir link en sus redes sociales

## Workflow git

- Repo: `https://github.com/maptiva/alojamiento-sol-termal.git` (rama `master`). Transferido desde `amschajari` — no usar la URL vieja (solo redirige).
- Publicado en GitHub Pages: `https://maptiva.github.io/alojamiento-sol-termal/`
- La cuenta local de trabajo es `maptiva` (dueña del repo) — las operaciones git se autentican con sus credenciales.
- Para iteraciones: modificar `index.html`, `git add -A`, commit con mensaje descriptivo, push a `master`. Pages se actualiza solo.

## Plan para la web final

Hoja de ruta para después de la aprobación. Se confirma con el cliente antes de tocar código (regla del proyecto).

### Estructura de páginas
A decidir tras aprobación. Dos caminos posibles:
- **One-page largo:** una sola Home con todas las secciones ancladas (modelo actual del prototipo). Mejor para SEO local de un único destino y más fácil de mantener.
- **Multi-página:** Inicio · Departamentos (con sub-página por tipo) · Ubicación y Entorno · Contacto · (opcional) FAQ. Mejor si crece el contenido (galerías temáticas separadas, blog, portugués).

Recomendación base: **multi-página**, porque las 3 galerías temáticas (por depto / zona termal / sitios de interés) crecen naturalmente como páginas internas y mejoran SEO.

### Bloques de galería temática
Tres bloques pensados para responder búsquedas específicas y alimentar SEO local:
1. **Por tipo de departamento** — dormitorio, cocina, baño, living, exterior por unidad. Responde a "cómo es el depto para 2/6".
2. **Zona termal** — Parque Termal, piletas, entorno natural, espejos de agua. Refuerza el diferencial "a pasos de las termas".
3. **Sitios de interés en Chajarí y alrededores** — la lista la arma el cliente (ver más abajo).

### Estándares técnicos a aplicar
- **Schema.org:** `LodgingBusiness` con `address` (Chajarí, Entre Ríos, AR), `geo`, `amenityFeature`, `image`, `telephone`, `url`. Revisar schema.org/LodgingBusiness.
- **Open Graph + Twitter Cards:** para que al compartir el link en WhatsApp/FB/IG se vea con preview.
- **Imágenes:** WebP/AVIF con fallback JPG, `alt` descriptivo por foto, `loading="lazy"` excepto el hero.
- **Performance:** PageSpeed ≥ 80 mobile (ya en checklist de lanzamiento), Core Web Vitals razonables.
- **Accesibilidad:** contraste WCAG AA, foco visible, `aria-label` en botones de íconos.
- **Privacidad (Ley 25.326):** si se suma formulario o analytics con cookies, hace falta aviso de privacidad. Sin formulario público no aplica.

### Sitios de interés — lista sugerida para validar con cliente
El cliente confirma la lista final (sí/no) y aporta los que considere. Esta es propuesta base:
- Parque Termal de Chajarí (el principal, obvio)
- Reserva natural pegada a Termas
- Espejo de agua dentro del Parque Termal (con puentes de madera, peces)
- Santa Ana y sus playas
- Complejo Termal de Federación (a ~50 km — muchos turistas combinan ambas termas)
- Costanera de Chajarí, plaza principal
- Concordia / Represa de Salto Grande (~100 km)
- Carnaval del País (Gualeguaychú, ~300 km) — turismo regional grande
- Paso de los Libres / Monte Caseros (Corrientes, cerca — útil para turistas de Brasil)
- Circuito termal completo de Entre Ríos (Colón, Villa Elisa, San José)

### Criterios para "cómo llegar" / distancias
- **No inventar distancias** (regla del proyecto). Pedir al cliente las reales o, si las quiere, proponerle un criterio simple:
  - Para sitios **dentro del Parque Termal**: distancia a pie o "a metros del alojamiento".
  - Para sitios **en Chajarí**: km desde el alojamiento (una sola cifra).
  - Para sitios **fuera de Chajarí**: km a la ciudad de referencia, sin ruta detallada.
- Consultar también: ¿quieren incluir tiempo estimado en auto? ¿Link a Google Maps con la ruta pre-armada? (Link es seguro y barato: `https://www.google.com/maps/dir/?api=1&destination=...`).
- Si el cliente prefiere no cargar con esto, se muestra solo el nombre + 1 línea descriptiva sin distancia.

### Extras opcionales (cotizar aparte)
- FAQ — alimenta SEO y permite que las IAs citen contenido estructurado.
- Versión en portugués (BR) — cotizar como adicional.
- Mini-guía descargable PDF "Qué hacer en Chajarí" — buen lead magnet para ads de FB/IG.

## Bitácora de decisiones

| Fecha | Decisión | Motivo |
|-------|----------|--------|
| 2026-08-18 | Prototipo en HTML/CSS estático en GitHub Pages | Validación rápida con cliente, sin costo de hosting |
| 2026-08-18 | No mostrar precios públicos | Decisión explícita del cliente en cuestionario |
| 2026-08-18 | WhatsApp como canal principal de conversión | Decisión del cliente + coherente con negocio chico |
| 2026-08-18 | Aplicar noindex al prototipo | No competir con futura web oficial en Google (consejo de referente) |
| 2026-08-18 | 3 KPI definidos: conversión WA, CAC, tasa de cierre | Enfoque en conversión, no en performance técnica (consejo de referente) |
| 2026-08-18 | Repo transferido a maptiva | Unificar proyectos de trabajo en cuenta de agencia |
| 2026-08-19 | Documentar acuerdos comerciales, bitácora, checklist de lanzamiento y reglas de noindex | Devolución de Qwen sobre AGENTS.md (proteger al freelancer) |

## Checklist de la reunión (hoy 15hs)

**Antes de la reunión:**
- [ ] Tener el prototipo abierto y listo para compartir pantalla
- [ ] Tener a mano las respuestas del cuestionario (ya las tenés)
- [ ] Tener papel y birome para tomar notas
- [ ] Mentalidad: asesor, no vendedor

**Durante la reunión:**
- [ ] Mostrar la maqueta como "visión", no producto terminado
- [ ] Definir alcance: qué secciones incluye, qué no
- [ ] Definir fotos: producción propia (¿incluido en base o adicional?)
- [ ] Definir logo: rediseño propio (¿incluido o adicional?)
- [ ] Definir mantenimiento: abono mensual, qué incluye
- [ ] NO hablar de números específicos
- [ ] Tomar notas de TODO lo que dicen

**Al cerrar la reunión:**
- [ ] Resumir acuerdos verbales
- [ ] Confirmar próximo paso: "les armo la propuesta formal por escrito"
- [ ] No presionar por respuesta inmediata

**Después de la reunión:**
- [ ] Pasar notas a limpio
- [ ] Armar propuesta formal con números
- [ ] Enviar por WhatsApp/mail