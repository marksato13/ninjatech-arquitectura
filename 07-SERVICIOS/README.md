# Catálogo de servicios NinjaSec

NinjaTech tiene once laboratorios técnicos documentados que cubren la operación
completa de una PYME. Ninguno es todavía un **servicio**.

La diferencia es concreta:

| Un laboratorio tiene | Un servicio necesita además |
|---|---|
| Cómo se montó una vez | Procedimiento repetible paso a paso |
| Capturas y notas | Requisitos previos verificables |
| El resultado final | Qué se le entrega al cliente al terminar |
| | Cuánto tarda |
| | Cómo se automatiza |
| | Cómo se integra con los demás |
| | Cómo se opera después de entregado |

Este catálogo cierra esa distancia. **Un laboratorio se vende una vez. Un
servicio se vende muchas veces y deja mantenimiento mensual.**

---

## El espinazo: una sola fuente de verdad

Este es el cambio de fondo. Hoy cada herramienta tiene su propio inventario y
los tres se contradicen al mes de instalarlos. El equipo deja de confiar en los
tres y vuelve al Excel.

La solución estándar en este oficio es declarar **una** fuente de verdad y que
todo lo demás derive de ella.

```
                    ┌──────────────────────────┐
                    │         NetBox           │
                    │  Fuente única de verdad  │
                    │  Sedes · racks · equipos │
                    │  Direcciones · VLAN      │
                    └────────────┬─────────────┘
                                 │
       ┌───────────────┬─────────┼─────────┬────────────────┐
       ▼               ▼         ▼         ▼                ▼
  ┌─────────┐    ┌─────────┐ ┌───────┐ ┌───────┐   ┌────────────────┐
  │  GLPI   │    │ Zabbix  │ │ Wazuh │ │Ansible│   │  Plataforma    │
  │ Mesa de │    │Monitoreo│ │ SIEM  │ │Ejecuta│   │  NinjaSec      │
  │ ayuda   │    │         │ │       │ │       │   │ Portal cliente │
  └─────────┘    └─────────┘ └───────┘ └───────┘   └────────────────┘
       │              │          │         │                │
       └──────────────┴──────────┴─────────┴────────────────┘
                   El cliente ve UNA sola realidad
```

### Por qué NetBox y no otro

NetBox existe exactamente para esto: es un inventario **intencional**, no
descubierto. Describe cómo *debe* estar la red. Todo lo demás (monitoreo,
agentes, automatización) se deriva de ahí, y lo que no coincide con NetBox es
una desviación que hay que explicar.

El orden importa. Si el inventario sale del descubrimiento automático, el
inventario refleja los errores de la red en vez de corregirlos.

### Qué aporta cada pieza

| Pieza | Papel | Deriva de NetBox |
|---|---|---|
| **NetBox** | Qué hay, dónde está, qué dirección tiene | — es el origen |
| **GLPI** | Tickets, garantías, contratos, ciclo de vida del activo | El inventario de equipos |
| **Zabbix** | Está arriba o abajo, y cuánto consume | Qué monitorear y con qué plantilla |
| **Wazuh** | Qué pasó y si fue un ataque | Dónde desplegar agentes |
| **Ansible** | Ejecuta el cambio en todos a la vez | El inventario dinámico |
| **Plataforma NinjaSec** | Lo que ve el cliente | Todo lo anterior, resumido |

### La pieza que lo vuelve negocio

La última fila. **La plataforma NinjaSec es lo que convierte esto en servicio
recurrente**: el cliente entra a su portal y ve su inventario, sus alertas, sus
tickets y sus hallazgos sin llamar a nadie.

Sin ese portal, vendes una instalación. Con él, vendes una suscripción.

---

## Los servicios

Cada uno tendrá su ficha según [`PLANTILLA-FICHA.md`](PLANTILLA-FICHA.md).

### Fundacionales · se implementan primero

| ID | Servicio | Base | Por qué va primero |
|---|---|---|---|
| **S-01** | Fuente de verdad de infraestructura | NetBox | Todo lo demás deriva de aquí. Sin esto, los otros servicios se contradicen. |
| **S-02** | Mesa de ayuda e inventario | GLPI | Es lo que el cliente **ve** y por lo que percibe que paga |
| **S-05** | Automatización | Ansible | Lo que hace rentable operar diez clientes en vez de dos |

### Operación

| ID | Servicio | Base | Depende de |
|---|---|---|---|
| S-03 | Monitoreo y alertas | Zabbix | S-01 |
| S-04 | Detección y respuesta | Wazuh | S-01, S-05 |
| S-09 | Archivos y permisos | Servidor de archivos | S-08 |
| S-10 | Virtualización | ESXi | S-01 |

### Red y perímetro

| ID | Servicio | Base | Depende de |
|---|---|---|---|
| S-06 | Perímetro en alta disponibilidad | pfSense | S-01 |
| S-07 | Red de acceso | Switches Cisco | S-01 |
| S-14 | Perímetro alternativo | FortiGate + MikroTik | S-01 |

### Identidad y nube

| ID | Servicio | Base | Depende de |
|---|---|---|---|
| S-08 | Identidad centralizada | Directorio activo | S-01 |
| S-11 | Nube híbrida | AWS | S-08 |

### Gobierno

| ID | Servicio | Base | Depende de |
|---|---|---|---|
| S-12 | Acompañamiento SGSI | ISO 27001 | S-01 a S-04 |
| S-13 | Auditoría de sistemas | COBIT / ISO 19011 | S-01 |

**S-12 y S-13 son los de mayor margen** y los que menos competencia tienen en el
mercado PYME peruano. También son los que **exigen** que S-01 a S-04 estén
puestos: no se puede auditar lo que no está inventariado ni monitoreado.

Ese es el argumento comercial completo: los servicios técnicos se venden por
necesidad, y abren la puerta a los de gobierno, que se venden por margen.

---

## Orden de conversión

No se convierten los catorce a la vez. El orden es:

1. **S-01 NetBox** · es el cimiento y ya existe material base
2. **S-02 GLPI** · es lo que el cliente ve
3. **S-05 Ansible** · desbloquea la rentabilidad del resto
4. **S-03 Zabbix** y **S-04 Wazuh** · la operación continua
5. El resto, por demanda real de cliente

Después de los tres primeros ya se puede vender un paquete completo. Los demás
se convierten cuando un cliente los pida, no antes.
