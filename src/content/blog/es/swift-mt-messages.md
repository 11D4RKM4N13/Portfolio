---
title: 'Mensajes MT'
description: Descripción de algunos de los mensajes MT.
date: 2026-12-10
tags: [Swift, Fundamentos, MT Messages]
level: beginner
series: Swit
seriesOrder: 2
draft: true
---

# Categorías
Los mensajes MT se agrupan en 10 categorías:
| Categoría | Tema | Ejemplo |
|-----------|------|---------|
| 0 | Mensajes de sistema | MT010, MT011 (Acuses de entrega) |
| 1 | Pagos y cheques de clientes | MT101, MT103, MT195, MT199 |
| 2 | Transferencias entre instituciones financieras | MT200, MT202, MT299 |
| 3 | Tesorería: Divisas, mercado monetario, derivados | MT300, MT320 |
| 4 | Cobranzas | MT400, MT410 |
| 5 | Valores (titulos) | MT540, MT548 |
| 6 | Metales preciosos y sindicaciones | MT600 |
| 7 | Cartas de créito y garantías | MT700, MT760 |
| 8 | Cheques de viajero | MT800 |
| 9 | Gestión de efectivo y estado de cuentas | MT900, MT910, MT940, MT942, MT950 |

## Mensajes que he utilizado por el momento
### MT101 - Request For Transfer
Lo envía un cliente, normalmente una empresa o un banco en nombre del cliente para pedir que se debiten una o varias cuentas y se paguen a terceros.
Puede lleva muchas transacciones en un solo mensaje cada uno con su beneficiario, monto, moneda y fecha. Es la base de los procesos de disperción de pagos.

### MT195 - Queries
Es un mensaje libre de la categoría 1 para hacer consultas o reportar un problema sobre un mensaje anterior. Suele referenciar el MT original, por ejemplo un MT101 e indicar qué pasó: rechazo, dato inválido o una pregunta.

### MT940 - Customer Statement Message
Es el extracto de fin de día de una cuenta. Trae saldo inicial, cada movimiento y el saldo final. Las empresas lo utilizan para conciliar.