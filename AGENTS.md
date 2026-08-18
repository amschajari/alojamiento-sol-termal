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

## Pendientes / a confirmar con el cliente

- [ ] **Distancias de Ubicación** (200 m termas / 300 m restaurantes / 400 m supermercados / 1 km centro de salud) — inventadas, hay que confirmar las reales.
- [ ] **Frase "Desde 2021"** — ya eliminada (era inventada), no reintroducir datos falsos.
- [ ] Confirmar textos definitivos de cada sección (copy).
- [ ] Definir stack final + alcance (reservas, formularios, etc.) tras la reunión.
- [ ] Mejorar fotos y logo con el tiempo (el cliente reconoce que son mejorables).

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

## Próximos pasos

- [ ] Reunión de presentación con el cliente (30-40 min, compartiendo pantalla o link de Pages).
- [ ] Confirmar distancias de Ubicación, textos definitivos y cualquier dato pendiente.
- [ ] Al aprobar: definir stack final (estático probablemente suficiente; evaluar React/Vite solo si hay reservas/forms/multilenguaje).
- [ ] Configurar esquema de medición: eventos GA4 en botones de WhatsApp + estructura UTM para ads de FB/IG.
- [ ] SEO final: schema `LodgingBusiness`, Google Business Profile, contenido semántico para IAs.

## Workflow git

- Repo: `https://github.com/maptiva/alojamiento-sol-termal.git` (rama `master`). Transferido desde `amschajari` — no usar la URL vieja (solo redirige).
- Publicado en GitHub Pages: `https://maptiva.github.io/alojamiento-sol-termal/`
- La cuenta local de trabajo es `maptiva` (dueña del repo) — las operaciones git se autentican con sus credenciales.
- Para iteraciones: modificar `index.html`, `git add -A`, commit con mensaje descriptivo, push a `master`. Pages se actualiza solo.