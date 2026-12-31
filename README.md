# App del cliente: salón de uñas

Página para agendar citas desde el teléfono, sin iniciar sesión. La sirve un Git Site de BlueStep
(`https://salonguaria.bluestep.net`, Config Assisted Sandbox).

- `index.html` es toda la app: sin compilación ni dependencias. La letra Rethink Sans viene de Google Fonts.
- Los datos se leen y guardan en BlueStep por medio del endpoint `/b/salon-citas-piloto` del mismo sitio.
- El teléfono guarda solo los códigos secretos de sus citas y el último nombre y teléfono escritos.
- Este repositorio no lleva datos de clientes, claves ni tokens.

## Publicar un cambio

1. `git push` a `main`.
2. En BlueStep, abrir el Git Site "Salón de Uñas - App del cliente" y presionar **Pull**.

| Campo del Git Site | Valor |
|---|---|
| Repository URL | `https://github.com/camadorbs/salon-unas-app` |
| Git Ref | `main` |
| Index Path | `index.html` |

`panel.html` es el panel de la dueña (`/spa/panel.html`). Pide sesión de BlueStep y usa el endpoint `/b/salon-panel`.
Incluye agenda, clientes, lista de espera, avisos por WhatsApp que envía la dueña, cobros, finanzas y ajustes. Un SINPE cuenta como ingreso cuando la dueña confirma el depósito.

El repositorio es público, así que el Git Site no necesita token.
