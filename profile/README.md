<div align="center">

<img src="./logo.png" width="120" alt="VANISUR"/>

# VANISUR

**Infraestructura digital para negocios**

Buenos Aires, Argentina · [vanisur.com](https://www.vanisur.com)

</div>

<br/>

VANISUR construye el sitio, el panel de gestión y el CRM que un negocio necesita para operar, hechos para su rubro y sostenidos por un cerebro central que controla las licencias de todos los clientes.

| Vertical | Demo |
|---|---|
| Comercio | [tienda.demo.vanisur.com](https://tienda.demo.vanisur.com) |
| Gastronomía | [gastro.demo.vanisur.com](https://gastro.demo.vanisur.com) |
| Concesionaria | [concesionaria.demo.vanisur.com](https://concesionaria.demo.vanisur.com) |
| Inmobiliaria | [inmobiliaria.demo.vanisur.com](https://inmobiliaria.demo.vanisur.com) |
| Seguros | [seguros.demo.vanisur.com](https://seguros.demo.vanisur.com) |
| Kiosco e importados | [kiosco](https://kiosco.demo.vanisur.com) · [importados](https://importados.demo.vanisur.com) |

**Cómo está construido**

- Un panel central (`vanisur-admin`) emite licencias JWT y las valida por API. Un sitio sin licencia válida no funciona.
- Los clientes viven aislados por políticas de fila (RLS) en una sola base PostgreSQL sobre Supabase.
- Un motor compartido (`crm-core`) se sincroniza a todas las verticales.
- Stack: Next.js, TypeScript, Node.js, Prisma, Supabase, Firebase, Vercel, Mercado Pago.

**En desarrollo**

- [VANISUR FLEX](https://www.vanisur.com/flex): operaciones logísticas en un solo flujo, pedidos (OMS), depósito (WMS) y transporte (TMS), con IA para asignación, picking y rutas. Prototipo existente; todavía no es contratable.
- [Vanisur Platform](https://www.vanisur.com/platform): identidad, memoria, acciones, permisos y auditoría para que agentes de IA operen una empresa de forma controlada. Hoy están disponibles los productos de IA aplicada y los verticales; Vanisur Trust está en desarrollo.

El código de los productos es privado. Para hablar de un proyecto: [vanisurdigital@gmail.com](mailto:vanisurdigital@gmail.com) o [vanisur.com](https://www.vanisur.com).

<br/>

<div align="center"><sub>Fundada y dirigida por <a href="https://github.com/EnzoEzequielMantovani">Enzo Mantovani</a></sub></div>
