
# Módulo: Procesamiento de Pagos - Motos Yamaha Colombia

## Problema
La creación de pagos para motos implicaba validar montos, calcular IVA y seguros, y procesar transacciones, todo mezclado en la vista sin separación de responsabilidades.

---

## Solución Arquitectónica

### 🏗️ Service Layer
Se creó `PagoService` para orquestar el flujo completo del pago, eliminando lógica de negocio de las vistas.

**Responsabilidades:**
- Coordinar Builder y Factory
- Procesar pagos usando la pasarela correcta
- Consultar estados de transacciones

### 🏭 Factory Pattern
`PasarelaFactory` decide qué pasarela usar según la variable de entorno `ENV_TYPE`:

| Entorno | Pasarela | Comportamiento |
|---------|----------|----------------|
| `DEV` | Simulada | Responde instantáneamente con datos fake |
| `PROD` | Real | Conecta con PSE, Nequi, DaviPlata |

**Archivo:** `infra/pasarela_factory.py`

### 🔨 Builder Pattern
`PagoBuilder` construye objetos de pago paso a paso con **Fluent Interface**, validando disponibilidad antes de guardar.

**Validaciones:**
- Cliente y moto válidos
- Precio dentro del rango permitido
- Método de pago soportado (PSE, NEQUI, DAVIPLATA, TARJETA)
- Número de cuotas entre 1 y 60

**Archivo:** `domain/pago_builder.py`

---

## Diagrama de Clases

```mermaid
classDiagram
    class CrearPago {
        +post(request) JsonResponse
    }
    
    class PagoService {
        -pasarela
        +__init__(tipo_pasarela)
        +procesar_pago(datos) dict
        +consultar_estado(transaccion_id) dict
        +listar_pagos_cliente(cliente_id) list
    }
    
    class PagoBuilder {
        -cliente_id
        -moto_id
        -monto_base
        -metodo_pago
        -cuotas
        -seguro
        +para_cliente(id) PagoBuilder
        +de_moto(id, precio) PagoBuilder
        +con_metodo(metodo) PagoBuilder
        +en_cuotas(num) PagoBuilder
        +con_seguro(bool) PagoBuilder
        +build() Pago
    }
    
    class PasarelaFactory {
        +crear_pasarela(tipo) Pasarela
    }
    
    class PasarelaSimulada {
        +procesar(datos) dict
        +consultar_estado(id) dict
    }
    
    class PasarelaReal {
        +procesar(datos) dict
        +consultar_estado(id) dict
    }
    
    class Pago {
        +cliente_id: int
        +moto_id: int
        +monto_total: Decimal
        +estado: str
        +transaccion_id: str
        +save()
    }
    
    CrearPago --> PagoService : usa
    PagoService --> PagoBuilder : construye con
    PagoService --> PasarelaFactory : obtiene pasarela
    PagoBuilder --> Pago : crea
    PasarelaFactory --> PasarelaSimulada : crea
    PasarelaFactory --> PasареlaReal : crea
    PagoService --> Pago : guarda
```

---

## Snippet Clave

```python
# services.py
def procesar_pago(self, datos):
    pago = (PagoBuilder()
            .para_cliente(datos['cliente_id'])
            .de_moto(datos['moto_id'], Decimal(str(datos['precio'])))
            .con_metodo(datos['metodo_pago'])
            .en_cuotas(datos.get('cuotas', 1))
            .con_seguro(datos.get('seguro', False))
            .build())
    
    resultado = self.pasarela.procesar({
        'monto': float(pago.monto_total),
        'metodo': pago.metodo_pago
    })
    
    if resultado['exito']:
        pago.transaccion_id = resultado['transaccion_id']
        pago.estado = resultado['estado']
        pago.save()
    
    return resultado
```

---

## Decisiones de Diseño

### ¿Por qué Builder?
- **Validación progresiva:** Cada método valida su dato antes de continuar
- **Fluent Interface:** Código legible: `.para_cliente().de_moto().build()`
- **Inmutabilidad:** El objeto solo se crea cuando `build()` confirma que todo es válido

### ¿Por qué Factory?
- **Cambio dinámico:** Cambia de simulación a producción con una variable de entorno
- **Open/Closed:** Agregar nuevas pasarelas (Bancolombia, BBVA) sin modificar código existente
- **Dependency Injection:** El Service recibe la pasarela, no la crea internamente

### ¿Por qué Service Layer?
- **Single Responsibility:** La vista solo captura request, el servicio procesa
- **Testeable:** Podemos probar la lógica sin HTTP
- **Reutilizable:** Otros módulos (reportes, conciliación) pueden usar `PagoService`

---

## Principios SOLID Aplicados

| Principio | Cómo se aplica |
|-----------|----------------|
| **S** - Single Responsibility | Vista = HTTP, Service = Lógica, Builder = Construcción |
| **O** - Open/Closed | Factory permite agregar pasarelas sin modificar código |
| **L** - Liskov Substitution | Todas las pasarelas implementan `procesar()` |
| **I** - Interface Segregation | Cada clase tiene métodos específicos a su rol |
| **D** - Dependency Inversion | Service recibe la pasarela (interface), no la instancia |

---

## Estructura del Proyecto

```
motos_yamaha/
├── domain/
│   └── pago_builder.py      # Patrón Builder
├── infra/
│   └── pasarela_factory.py  # Patrón Factory
├── models.py                # Modelo Pago
├── services.py              # Service Layer
└── views.py                 # Vistas (< 15 líneas)
```

---

## Tecnologías
- **Django 5.1.5** - Framework web
- **Python 3.11+** - Lenguaje
- **SQLite** - Base de datos
- **Bootstrap 5** - Frontend

---

## Equipo
**Proyecto:** E-commerce Motos Yamaha Colombia  
**Funcionalidad implementada:** Simulación de Pasarela de Pagos  
**Fecha:** Febrero 2026