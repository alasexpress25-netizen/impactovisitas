# ImpactoTV: base de conocimiento para la asesoría

**Corte de datos:** 28/11/2026, tarde.
**Fuentes:** Supabase (proyecto `sdfwredxmyawvolxuifp`, solo lectura), publicidade.alastecno.com y conversaciones con el dueño.
**Etiquetas:** [BD] base de datos · [WEB] sitio · [DUEÑO] dicho por el dueño · [CALC] cálculo · [?] por confirmar

## Cómo usar este archivo
- Adjuntarlo al empezar un chat nuevo.
- Antes de afirmar precios, clientes u horarios, volver a consultar la base: cambian.

## 1. Negocio
- Publicidad DOOH en Imbituba; pantalla activa en Arroio. [BD][WEB]
- Meta: al menos 10 clientes. [DUEÑO]
- Foco actual: terminar Arroio antes de vender en Campo Duna. Sin segunda pantalla en Arroio. [DUEÑO]
- Prospectos: negocios locales con dueño presente, unos 5 km desde la entrada de Arroio. Sin gasolineras. [DUEÑO]
- Rol pedido: asesor comercial del dueño. [DUEÑO]

## 2. Planes vigentes [BD]
| Plan | R$/mes | Descripción resumida |
|---|---|---|
| Básico | 200 | "Tudo do Padrão", promoción hasta enero/27 |
| Padrão | 300 | Spot 15-30 s, hasta 2 pantallas, arte animada, rotación diaria, comprobante online |
| Premium | 450 | Hasta 4 pantallas, "visto 4 veces más", mensajes, exclusividad de rubro, 1 video por trimestre, informe mensual, cupos limitados |

Cifras anteriores (350/550/900 y 150/300) no coinciden con la base.

## 3. Contrato de anunciantes (vigente: v2-2026-11; v1 archivada) [BD]
- Permanencia mínima: 3 meses. Multa: mensualidad por los meses que falten.
- Cobro por Mercado Pago, vence el día 5.
- Después de la permanencia: cancelación con 5 días de aviso.
- Suspensión posible tras 5 días sin pago.

## 4. Cesión de espacio para pantalla (pantalla-v3) [BD]
- El local cede espacio y recibe Premium gratis y arte.
- Mínimo 12 meses, renovación automática, aviso de 3 meses para no renovar.
- Solicitudes registradas: 0.

## 5. Clientes
- **Farmácia IbiraFarma:** primer cliente, cerrado esta semana. Contenido aún sin crear: la dueña enviará los videos; por eso no está en la base ni en la pantalla. [DUEÑO]
  - Plan Básico (R$ 200) con descuento de primer cliente: diciembre a R$ 150. Contrato de 3 meses. [DUEÑO]
  - El dueño creará una suscripción única para clientes especiales. [DUEÑO]
  - Pedido de material ya enviado; en espera. Se atrasó porque abre un local nuevo en la praia de Ibiraqueira. [DUEÑO]
  - [?] Valor de los meses 2 y 3.
- **Dueños de la Arena (videos Arena Gatense y Los Primos):** primeros en confiar. Publicidad prometida y entregada, con 50 segundos permitidos. No es un error de duración. [DUEÑO]
- Las 3 suscripciones de prueba se **borraron el 28/11** a pedido del dueño, junto con sus 3 eventos y 3 aceptaciones de contrato (borrado en cascada). [BD]
- Suscripciones reales: a partir de diciembre de 2026. [DUEÑO]
- Las fichas en `clientes` y los leads de prueba no se tocaron. [BD]

## Prospección
- Los Primos ya está con nosotros: no visitar. [DUEÑO]
- El dueño vive al lado de The Box Barbearia: contacto prioritario. [DUEÑO]

## Idioma
- El dueño es argentino, casado con una brasileña. Entiende portugués, pero le cuesta hablarlo: con los nervios le sale el español. [DUEÑO]
- Está haciendo un curso de portugués del Estado. [DUEÑO]
- Cómo ayudar: frases cortas en portugués con pronunciación aproximada, práctica por rol, video de la pantalla y detalles por WhatsApp.

## 6. Pantalla (restaurante de la Arena Gatense)
- Enciende sola a las 18:00 y apaga a las 00:00, lunes a viernes. Probada 2 meses sin intervención; funciona perfecto. [DUEÑO]
- Sábado y domingo el restaurante cierra y solo abre el bar: no se emite, es lo esperado. [DUEÑO]
- Público entre semana: jugadores y familias que entran, compran en el mostrador y salen; otros comen dentro. Falta cifra de personas. [DUEÑO]
- Reproducciones registradas desde 19/11: 4.163. [BD]
- `screen_schedules` (lun-vie 18-00, fuente de las alertas) coincide. Los campos de horario de `screens` (lun-sáb 9-21) están desactualizados. [BD]
- Las reproducciones prueban que el video se mostró, no cuánta gente lo vio.

## 7. Playlist actual [BD]
| Orden | Contenido | Segundos |
|---|---|---|
| 1 | Arena | 58 |
| 2 | Biolink | 30 |
| 3 | Flor de Baunilha | 25 |
| 4 | Los Primos | 52 |
| 5 | Bot La Visual MK | 41 |
| 6 | Alas | 20 |
| 7 | La Visual | 31 |

- Vuelta completa: 257 s. Cada anuncio sale unas 14 veces por hora. [CALC]
- Arena (58 s) y Los Primos (52 s): acuerdo especial con los dueños (50 s). Bot La Visual MK dura 41 s.
- Los archivos de media no tienen cliente asignado.
- La oferta de "hasta 2 o 4 pantallas" es el límite de cada plan, no una promesa de emisión actual en ese número. Aclararlo al vender: hoy hay 1. [DUEÑO]

## 8. Leads del sitio [BD]
- 3 registros (2 Alas Express, 1 SalonPro), ninguno marcado como contactado.

## 9. Riesgos antes de vender
1. Básico (R$200) con todo el Padrão (R$300) es un **gancho intencional** para captar clientes [DUEÑO]. [?] Definir qué pagan después de enero/27 quienes entren con la promoción.
2. ~~El sitio decía "telas LED", "milhares de pessoas", "24h", "4 cidades", "87% recall"~~: corregido en impactotv.alastecno.com el 28/11 (ver sección 14). [?] Falta revisar publicidade.alastecno.com: dice "telas LED", "milhares de pessoas" y "Cancele quando quiser" (contradice la permanencia de 3 meses).

## 10. Pendiente de preguntar
- IbiraFarma: plan, precio y fecha de inicio; recibir sus videos.
- Estado de Flor de Baunilha y Biolink (¿pagan, canje, propios?).
- Afluencia del Arena en cifras, por día y hora.
- Costos mensuales.
- Horas semanales disponibles para vender.

## No revisado
Código del sitio y del panel, funciones del servidor, seguridad, pagos dentro de Mercado Pago.

## 11. Registro de visitas (nuevo, 28/11/2026)
- Tabla `public.visitas_prospectos` en el mismo proyecto Supabase (`sdfwredxmyawvolxuifp`). Acceso solo para el usuario admin (RLS). [BD]
- Campos: fecha_visita, negocio, rubro, contacto, telefono, direccion, instagram, canal (visita/whatsapp/llamada), hablo_con_dueno, estado (pendiente/contactado/interesado/negociando/cerrado/rechazado), que_dijo, objecion, plan_ofrecido, proximo_paso, fecha_seguimiento, notas. [BD]
- Se carga desde un `index.html` aparte (repositorio separado, con login). Al empezar un chat: consultar esta tabla antes de aconsejar sobre prospectos. [DUEÑO]
- Rubros y negocios sugeridos para la primera ronda (criterio del asesor, a validar en terreno): Home Construction, Academia Pulso, The Box Barbearia (vecino), 101 Ferragens, WJ Ferragens; luego Israel Cortes, uLip, Auto Mecânica, Corrêa Auto Center. [?]

## 12. Panel de visitas: estructura (28/11/2026) [DUEÑO]
- Repo público `impactovisitas` en GitHub Pages (alasexpress25-netizen.github.io/impactovisitas). Login con el usuario admin de Supabase Auth (`impacto3d@alastecno.com`).
- Menú lateral con 3 secciones:
  1. **Inicio:** seguimientos pendientes o atrasados + filtros por estado (todos, pendiente, contactado, interesado, negociando, cerrado, rechazado) y listado.
  2. **Clientes:** listado completo con buscador y botones Editar y Eliminar; botón "+ Nuevo" abre el formulario en un popup.
  3. **Datos para Claude:** resumen en Markdown (seguimientos + detalle de cada negocio) con botones Copiar y Descargar .md.
- Para que el asesor no tenga que consultar Supabase: pegar o adjuntar el .md de "Datos para Claude" en un chat nuevo, junto con este archivo.
- El registro de prueba ya fue borrado por el dueño (28/11).

## 13. Prospectos cargados y WhatsApp (28/11/2026)
- Se cargaron 9 prospectos de Arroio en `visitas_prospectos`, estado pendiente (datos de Google Maps, sin verificar): Home Construction, Academia Pulso, The Box Barbearia (vecino), 101 Ferragens, WJ Ferragens, Barbearia Israel Cortes, uLip Barber Club, Corrêa Auto Center, Br Auto Parts. [BD]
- Excluidos a propósito: Auto Mecânica Primos (ya es cliente) y los de Campo Duna (foco en Arroio). [DUEÑO]
- El panel tiene botón **WhatsApp** en Inicio y Clientes (solo celulares; los fijos muestran **Llamar**). Abre WhatsApp con el mensaje listo y el dueño toca Enviar; no envía solo. [DUEÑO]
- Plantillas en portugués: primer contacto (oferta R$ 300 por R$ 200 hasta enero, 3 meses), seguimiento y pedir material a un cliente cerrado. El mensaje se puede editar antes de abrir. Al abrir, marca el prospecto como contactado por WhatsApp si estaba pendiente.
- En el popup de cada negocio hay un botón **Enviar mi contacto por WhatsApp**: durante la visita, el dueño le dice al prospecto "te envío un mensaje para que tengas mi contacto", así el prospecto lo guarda y él ya tiene el número en la base. Usa la plantilla "Guardar mi contacto", que incluye el número +55 48 99198-1937 escrito en el texto y funciona con el celular escrito en el formulario, aunque el negocio aún no esté guardado. No marca el negocio como contactado. [DUEÑO]

## 14. Embudo de mensajes y sitio impactotv.alastecno.com (28/11/2026)
- Embudo: **mensaje de WhatsApp → impactotv.alastecno.com** (conocer el concepto, sin precios) → **publicidade.alastecno.com** (solo fondo del embudo: planos y contrato). [DUEÑO]
- Primer mensaje (plantilla "Primer contacto" del panel): pregunta de dolor (anuncio en Instagram que poca gente del barrio ve), problema (el feed pasa rápido), solución (TV en el restaurante de la Arena Gatense, video hecho por el dueño) y un único CTA: abrir el sitio. **Sin precios.** [DUEÑO]
- Ya no dice que es argentino: por WhatsApp hay traducción, eso lo dice en persona. [DUEÑO]
- Nueva plantilla **"Proposta com valor"** (después del interés): Padrão R$ 300, hasta enero R$ 200, video 15-30 s producido por él, aprobación previa, comprobante online, mínimo 3 meses. Más "Seguimiento", "Pedir material" y "Guardar mi contacto".
- Sitio corregido (se entrega `index.html` nuevo para el repo `impactotv`): se quitó "24 horas", "telas LED 32"", "4 cidades / Garopaba, Tubarão, Laguna" como red activa, "87% recall", "3x exposición", "zero falhas", "watchdog 24/7", "postos de gasolina", "vagas limitadas" y "mais inovadora do litoral". Ahora dice: 1 tela activa en Arroio, lun-vie 18h-00h, ~14 veces por hora por anuncio (hoy), video incluido con aprobación previa, "anunciante fundador". Las fotos de barbería y café quedaron rotuladas como ilustración. [DUEÑO]
- El mapa deja Imbituba encendida y las otras ciudades en gris ("regiones que pretendemos atender"). [?] Confirmar si esa expansión es real o quitarlas.
- "Nossa Rede Atual" ahora lista solo pantallas con `activa = true` desde Supabase. Se agregó WhatsApp (48) 99198-1937 en Contacto.
- Pendiente: corregir publicidade.alastecno.com (no está en el zip); formulario-clientes.html tiene una meta description con "rede de telas… litoral".

## 15. Cambios en planes y contrato (28/11/2026)
- Planes en Supabase (`planes.descripcion`): "Até N telas" → "No máximo N telas na rede" (límite del plan, no promesa); Premium: "Até 4× mais exposição, conforme a rede cresce"; Padrão: "Mais exposição a cada nova tela (até 2)". "Vagas limitadas" se mantiene: regla interna de 1 Premium por pantalla, no se explica al cliente. [DUEÑO]
- La página publicidade muestra el aviso: hoy hay 1 pantalla activa; el número de pantallas de cada plan es el límite. [DUEÑO]
- **Contrato v2-2026-11 vigente** (la v1 quedó archivada; las aceptaciones guardan su propio texto): "telas LED/digitais" → "telas digitais"; nueva 2.3 (hoy 1 pantalla activa en la Arena Gatense; el número de pantallas del plan es el máximo); nueva 2.4 (exhibe lun-vie 18h-00h, sujeto a cambios con aviso); 8.1 remite a 2.4; nueva 8.4 (la comprobación es del registro de exhibiciones; sin garantía de personas alcanzadas, ventas o resultados). [DUEÑO]
- El dueño hará revisar el contrato con un abogado. [DUEÑO]
- [?] Qué pagan después de enero/27 quienes entren con la promoción del Básico: el contrato (3.3) solo dice que las promociones valen por el período descrito en el plan.
- Videos: el de Instagram 9:16 (17 s, "comprovante de reprodução real", CTA "Comente TELA") está correcto. El video largo `impactotv.mp4` del zip (110 s) tiene frases viejas ("nova rede de publicidade digital", "milhares de pessoas", "watchdog", "máxima disponibilidade"): no usar. El video lavisualmk.mp4 (31 s) es de la agencia LaVisualMk e incluye "Rede própria em locais de alto fluxo" y "diagnóstico gratuito".
