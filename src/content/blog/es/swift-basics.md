---
title: 'Conocimientos básicos de Swift'
description: Todo lo que he aprendido de la mensajería Swift.
date: 2026-12-10
tags: [Swift, Fundamentos]
level: beginner
series: Swit
seriesOrder: 1
draft: true
---

# Servicios de mensajería principales de Swift
**FileAct** y **FIN** son dos de los principales servicios de mensajería que ofrece la red Swift por medio de SwiftNet.

## FIN
Es el servicio de los mensajes MT clásicos (MT101, MT195, MT940, MT942...). Cada uno de estos mensajes tiene una estructura fija, campos con etiquetas y
límites de tamaño. Funciona en modo _store-and-forward_ Swift guarda el mensaje y lo entrega al BIC destinatario, valida la sintaxis del mensaje y garantiza la entrega.

## FileAct
Es el servicio que permite enviar cualquier contenido y tamaño: XML ISO 20022, archivos planos, lotes o incluso un MT dentro de un archivo. Swift no valida lo que hay dentro solo lo transporta.

# BIC
El BIC (Business Identifier Code) también llamado *"código swift"* identifica una institución financiera en la red Swift. Tiene 8 u 11 caracteres.
- Ejemplo: 
    - BPOP CO BB XXX

* Institución (4 Letras)
* País (2 Letras ISO)
* Ubicación (2 Caracteres)
* Branch (3 Caracteres opcionales)