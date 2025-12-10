# API Endpoint: Save Purchase Order

## Información General

**Cloud Function**: `savePurchaseOrder`  
**Proyecto**: `kontroll-platform`  
**Región**: `us-central1`  
**URL**: `https://us-central1-kontroll-platform.cloudfunctions.net/savePurchaseOrder`  
**Método HTTP**: `POST`  
**Autenticación**: Firebase Authentication (Bearer Token)  
**Content-Type**: `application/json`

---

## Descripción

Este endpoint permite guardar una o múltiples órdenes de compra en el sistema Kontroll Platform. El endpoint acepta un array de órdenes de compra y las procesa de forma transaccional, validando cada campo según las reglas de negocio establecidas.

---

## Request Headers

```http
POST /savePurchaseOrder HTTP/1.1
Host: us-central1-kontroll-platform.cloudfunctions.net
Content-Type: application/json
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

### Headers Requeridos

| Header | Tipo | Descripción |
|--------|------|-------------|
| `Authorization` | string | Token de autenticación de Firebase. Formato: `Bearer <token>` |
| `Content-Type` | string | Debe ser `application/json` |

---

## Request Body

El endpoint acepta un objeto JSON con la siguiente estructura:

```jsona
{
  "companyId": "string (requerido)",
  "userId": "string (requerido)",
  "purchaseOrders": [
    {
      // Ver estructura detallada abajo
    }
  ]
}
```

### Campos del Root Object

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `companyId` | string | ✅ | Identificador único de la compañía. Usado para multi-tenancy |
| `userId` | string | ✅ | ID del usuario que crea/actualiza las órdenes |
| `purchaseOrders` | array | ✅ | Array de órdenes de compra a guardar (mínimo 1, máximo 100) |

---

## Estructura de Purchase Order

### Campos de Identificación Básica

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `purchaseOrder` | string | ✅ | **Número de orden de compra**. Identificador principal (ej: "4300007019") |
| `documentType` | string | ❌ | Tipo de documento (ej: "Standard PO", "Express PO", "Blanket PO", "Service PO", "Emergency PO") |
| `entityId` | string | ❌ | ID de la entidad legal dentro de la compañía |

### Campos de Información Comercial

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `seller` | string | ❌ | Código o ID del vendedor asignado |
| `buyer` | string | ❌ | Código o ID del comprador responsable |
| `supplierName` | string | ✅ | **Nombre del proveedor**. Identificación del supplier |
| `paymentMethod` | string | ❌ | Método de pago (ej: "NET30", "NET15", "PREPAID") |
| `paymentTerms` | string | ❌ | Descripción textual de los términos de pago (ej: "30 días", "Prepago") |

### Campos de Logística

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `origin` | string | ❌ | Lugar de origen del envío (ciudad, estado, país) |
| `destination` | string | ❌ | Lugar de destino del envío (ciudad, estado, país) |
| `incoterm` | string | ❌ | Código del Incoterm (ej: "FOB", "CIF", "EXW", "DAP", "DDP") |
| `incotermName` | string | ❌ | Nombre completo del Incoterm (ej: "Free On Board", "Cost, Insurance and Freight") |
| `currency` | string | ✅ | **Código de moneda ISO 4217** (ej: "USD", "EUR", "COP") |
| `packageType` | string | ❌ | Tipo de empaque o unidad (ej: "M2", "KG", "EA", "PCS") |

### Campos de Fechas (ISO 8601)

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `orderDate` | string | ✅ | **Fecha de creación de la orden**. Formato: `YYYY-MM-DDTHH:mm:ssZ` |
| `requestedDate` | string | ❌ | Fecha solicitada de entrega por el comprador |
| `confirmDate` | string | ❌ | Fecha de confirmación de la orden |
| `supplierDate` | string | ❌ | Fecha en que el proveedor confirmó la orden |
| `confirmDatePlant` | string | ❌ | Fecha de confirmación en planta de producción |
| `requiredDatePlant` | string | ❌ | Fecha requerida de disponibilidad en planta |
| `orderDeliveryDate` | string | ❌ | Fecha de entrega efectiva de la orden |
| `supplierActualDeliveryDate` | string | ❌ | Fecha real de entrega por parte del proveedor |
| `eta` | string | ❌ | Fecha estimada de arribo (Estimated Time of Arrival) |

### Campos Financieros

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `currencyTotalCashExcludingTax` | string | ❌ | **Total sin impuestos**. String para evitar problemas de precisión decimal |
| `currencyTotalCashIncludingTax` | string | ❌ | **Total con impuestos incluidos**. String para evitar problemas de precisión decimal |
| `totalTaxValue` | number | ❌ | Valor total de impuestos aplicados |

### Campos de Relaciones

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `items` | array | ✅ | **Array de productos/líneas de la orden** (ver estructura `IProduct`) |

---

## Estructura de los productos (Items)

Cada producto dentro del array `items` debe tener la siguiente estructura:

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `sku` | string | ✅ | **SKU o código del producto**. Identificador único del artículo |
| `description` | string | ❌ | Descripción detallada del producto |
| `requiredAmount` | number | ✅ | **Cantidad solicitada** del producto |
| `confirmQuantity` | number | ✅ | **Cantidad confirmada** por el proveedor |
| `pendingQuantity` | number | ❌ | Cantidad pendiente de confirmación (`requiredAmount - confirmQuantity`) |
| `unitValue` | number | ✅ | **Valor unitario** del producto |
| `totalAmount` | number | ✅ | **Valor total** de la línea (`unitValue * confirmQuantity`) |
| `unit` | string | ❌ | Unidad de medida (ej: "PCS", "KG", "M2", "EA", "HRS") |
| `currency` | string | ❌ | Moneda del producto (por defecto hereda de la orden) |
| `position` | number | ❌ | Posición/orden del producto en la lista (para ordenamiento visual) |
| `taxRatePercentage` | number | ❌ | Porcentaje de impuestos aplicable (ej: 19 para 19%) |
| `confirmDate` | string | ❌ | Fecha de confirmación del producto específico |
| `requiredDatePlant` | string | ❌ | Fecha requerida del producto en planta |
| `confirmPendingDate` | string | ❌ | Fecha pendiente de confirmación para entregas parciales |

---

## Response Codes

### Códigos de Éxito

| Código | Descripción | Caso de Uso |
|--------|-------------|-------------|
| `200` | **OK** | Todas las órdenes se guardaron exitosamente |
| `207` | **Multi-Status** | Algunas órdenes se guardaron, otras fallaron (respuesta parcial) |

### Códigos de Error del Cliente (4xx)

| Código | Descripción | Caso de Uso |
|--------|-------------|-------------|
| `400` | **Bad Request** | Formato JSON inválido, campos requeridos faltantes, validación de tipos fallida |
| `401` | **Unauthorized** | Token de autenticación ausente, inválido o expirado |
| `403` | **Forbidden** | Usuario no tiene permisos para crear órdenes en esta compañía |
| `413` | **Payload Too Large** | El request excede el límite de 100 órdenes por petición |
| `422` | **Unprocessable Entity** | Datos válidos pero reglas de negocio no cumplidas |

### Códigos de Error del Servidor (5xx)

| Código | Descripción | Caso de Uso |
|--------|-------------|-------------|
| `500` | **Internal Server Error** | Error inesperado en el servidor |
| `503` | **Service Unavailable** | Firestore temporalmente no disponible |
| `504` | **Gateway Timeout** | La operación tomó más tiempo del permitido (>60s) |

---

## Response Body - Éxito (200 OK)

```json
{
  "success": true,
  "message": "Purchase orders saved successfully",
  "data": {
    "saved": 3,
    "failed": 0,
    "total": 3,
    "orders": [
      {
        "purchaseOrder": "4300007019",
        "status": "saved",
        "id": "po_abc123def456",
        "timestamp": "2025-12-10T15:30:45.123Z"
      },
      {
        "purchaseOrder": "4300007020",
        "status": "saved",
        "id": "po_xyz789uvw012",
        "timestamp": "2025-12-10T15:30:45.456Z"
      },
      {
        "purchaseOrder": "4300007021",
        "status": "saved",
        "id": "po_mno345pqr678",
        "timestamp": "2025-12-10T15:30:45.789Z"
      }
    ]
  },
  "timestamp": "2025-12-10T15:30:45.900Z"
}
```
---

## Response Body - Error Total (400 Bad Request)

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "field": "purchaseOrders[0].purchaseOrder",
        "message": "Field is required",
        "value": null
      },
      {
        "field": "purchaseOrders[0].items",
        "message": "Must contain at least one item",
        "value": []
      },
      {
        "field": "purchaseOrders[1].currency",
        "message": "Invalid currency code. Must be ISO 4217 format",
        "value": "DOLLAR"
      }
    ]
  },
  "timestamp": "2025-12-10T15:30:45.900Z"
}
```

---

## Códigos de Error Específicos

| Código | Descripción | HTTP Status |
|--------|-------------|-------------|
| `VALIDATION_ERROR` | Error en validación de campos | 400 |
| `MISSING_REQUIRED_FIELD` | Campo obligatorio faltante | 400 |
| `INVALID_FORMAT` | Formato de dato inválido | 400 |
| `INVALID_DATE_FORMAT` | Fecha no cumple ISO 8601 | 400 |
| `INVALID_CURRENCY` | Moneda no es ISO 4217 | 400 |
| `COMPANY_NOT_FOUND` | Compañía no existe | 404 |
| `USER_NOT_AUTHORIZED` | Usuario sin permisos | 403 |
| `EMPTY_ITEMS_ARRAY` | Array de items vacío | 400 |
| `INVALID_STATUS` | Estado no permitido | 400 |
| `FIRESTORE_ERROR` | Error al escribir en Firestore | 500 |
| `TIMEOUT_ERROR` | Operación excedió tiempo límite | 504 |

---

## Ejemplos de Request

### Ejemplo 1: Guardar una sola orden de compra

```json
{
  "companyId": "kontroll-tech-123",
  "userId": "user-abc-456",
  "purchaseOrders": [
    {
      "purchaseOrder": "4300007019",
      "documentType": "Standard PO",
      "supplierName": "TPC WIRE Y CABLE CORP DBA PITTSBURG",
      "paymentMethod": "NET30",
      "paymentTerms": "30 días",
      "origin": "Pittsburgh, PA",
      "destination": "Miami, FL",
      "incoterm": "FOB",
      "incotermName": "Free On Board",
      "currency": "USD",
      "orderDate": "2025-01-05T05:00:00.000Z",
      "requestedDate": "2025-01-15T05:00:00.000Z",
      "requiredDatePlant": "2025-01-20T05:00:00.000Z",
      "documentStatus": "PENDING",
      "currencyTotalCashExcludingTax": "3187.50",
      "currencyTotalCashIncludingTax": "3506.25",
      "totalTaxValue": 318.75,
      "transitTime": 7,
      "eta": "2025-01-22T05:00:00.000Z",
      "items": [
        {
          "sku": "CABLE-001",
          "description": "Cable de alimentación 12V",
          "requiredAmount": 100,
          "confirmQuantity": 80,
          "unitValue": 25.50,
          "totalAmount": 2550.00,
          "pendingQuantity": 20,
          "unit": "PCS",
          "currency": "USD",
          "position": 10,
          "taxRatePercentage": 19,
          "confirmDate": "2025-01-04T05:00:00.000Z",
          "requiredDatePlant": "2025-01-20T05:00:00.000Z"
        },
        {
          "sku": "CONN-002",
          "description": "Conector USB Type-C",
          "requiredAmount": 50,
          "confirmQuantity": 50,
          "unitValue": 12.75,
          "totalAmount": 637.50,
          "pendingQuantity": 0,
          "unit": "PCS",
          "currency": "USD",
          "position": 20,
          "taxRatePercentage": 19,
          "confirmDate": "2025-01-04T05:00:00.000Z",
          "requiredDatePlant": "2025-01-20T05:00:00.000Z"
        },
        {
          "sku": "RESIST-003",
          "description": "Resistencia 10K Ohm",
          "requiredAmount": 200,
          "confirmQuantity": 150,
          "unitValue": 0.85,
          "totalAmount": 170.00,
          "pendingQuantity": 50,
          "unit": "PCS",
          "currency": "USD",
          "position": 30,
          "taxRatePercentage": 19,
          "confirmDate": "2025-01-04T05:00:00.000Z",
          "requiredDatePlant": "2025-01-20T05:00:00.000Z"
        }
      ]
    }
  ]
}
```

### Ejemplo 2: Guardar múltiples órdenes de compra

```json
{
  "companyId": "kontroll-tech-123",
  "userId": "user-abc-456",
  "purchaseOrders": [
    {
      "purchaseOrder": "4300007020",
      "documentType": "Express PO",
      "supplierName": "ACME Electronics Components Ltd.",
      "paymentMethod": "NET15",
      "paymentTerms": "15 días",
      "origin": "Austin, TX",
      "destination": "Orlando, FL",
      "incoterm": "CIF",
      "incotermName": "Cost, Insurance and Freight",
      "currency": "USD",
      "orderDate": "2025-01-03T05:00:00.000Z",
      "requestedDate": "2025-01-10T05:00:00.000Z",
      "confirmDate": "2025-01-04T05:00:00.000Z",
      "supplierDate": "2025-01-04T08:00:00.000Z",
      "documentStatus": "APPROVED",
      "currencyTotalCashExcludingTax": "5420.00",
      "currencyTotalCashIncludingTax": "5962.00",
      "totalTaxValue": 542.00,
      "transitTime": 3,
      "eta": "2025-01-11T05:00:00.000Z",
      "items": [
        {
          "sku": "CHIP-004",
          "description": "Microcontrolador ARM Cortex-M4",
          "requiredAmount": 25,
          "confirmQuantity": 25,
          "unitValue": 45.80,
          "totalAmount": 1145.00,
          "pendingQuantity": 0,
          "unit": "PCS",
          "currency": "USD"
        },
        {
          "sku": "CAP-005",
          "description": "Capacitor cerámico 100nF",
          "requiredAmount": 500,
          "confirmQuantity": 500,
          "unitValue": 0.15,
          "totalAmount": 75.00,
          "pendingQuantity": 0,
          "unit": "PCS",
          "currency": "USD"
        }
      ]
    },
    {
      "purchaseOrder": "4300007022",
      "documentType": "Service PO",
      "supplierName": "Professional Services Corp.",
      "paymentMethod": "NET30",
      "paymentTerms": "30 días",
      "origin": "New York, NY",
      "destination": "Chicago, IL",
      "incoterm": "DAP",
      "incotermName": "Delivered at Place",
      "currency": "USD",
      "orderDate": "2025-01-01T05:00:00.000Z",
      "requestedDate": "2025-01-08T05:00:00.000Z",
      "confirmDate": "2025-01-02T05:00:00.000Z",
      "documentStatus": "APPROVED",
      "currencyTotalCashExcludingTax": "8750.00",
      "currencyTotalCashIncludingTax": "9625.00",
      "totalTaxValue": 875.00,
      "transitTime": 2,
      "eta": "2025-01-09T05:00:00.000Z",
      "items": [
        {
          "sku": "CONSULT-008",
          "description": "Consultoría técnica especializada",
          "requiredAmount": 40,
          "confirmQuantity": 40,
          "unitValue": 125.00,
          "totalAmount": 5000.00,
          "pendingQuantity": 0,
          "unit": "HRS",
          "currency": "USD"
        },
        {
          "sku": "TRAINING-009",
          "description": "Capacitación en nuevas tecnologías",
          "requiredAmount": 20,
          "confirmQuantity": 20,
          "unitValue": 200.00,
          "totalAmount": 4000.00,
          "pendingQuantity": 0,
          "unit": "HRS",
          "currency": "USD"
        }
      ],
      "additionalFields": [
        {
          "field": "proyecto",
          "reference": "Modernización IT 2025",
          "frontendLocation": "detail",
          "type": "text",
          "label": "Proyecto",
          "visible": ["admin", "user"],
          "isActive": true
        }
      ]
    }
  ]
}
```
---

## Reglas de Validación

### Validaciones de Campos Requeridos
- ✅ `purchaseOrder` es obligatorio y debe ser único por compañía
- ✅ `supplierName` es obligatorio
- ✅ `currency` es obligatorio y debe ser código ISO 4217
- ✅ `orderDate` es obligatorio y debe ser formato ISO 8601
- ✅ `status` es obligatorio y debe ser un valor válido del enum
- ✅ `items` debe contener al menos 1 producto

### Validaciones de Productos
- ✅ Cada producto debe tener `sku`, `requiredAmount`, `confirmQuantity`, `unitValue`, `totalAmount`
- ✅ `totalAmount` debe ser igual a `unitValue * confirmQuantity`
- ✅ `pendingQuantity` debe ser igual a `requiredAmount - confirmQuantity`
- ✅ Las cantidades no pueden ser negativas

### Validaciones de Fechas
- ✅ Todas las fechas deben estar en formato ISO 8601
- ✅ `orderDate` no puede ser futura
- ✅ `requestedDate` debe ser posterior a `orderDate`
- ✅ `confirmDate` (si existe) debe ser posterior a `orderDate`

### Validaciones Financieras
- ✅ `currencyTotalCashExcludingTax` debe ser la suma de todos los `totalAmount` de los items
- ✅ `totalTaxValue` debe ser consistente con los porcentajes de impuestos
- ✅ `currencyTotalCashIncludingTax` = `currencyTotalCashExcludingTax` + `totalTaxValue`

---

## Ejemplos de Uso con curl

### Guardar una orden

```bash
curl -X POST \
  https://us-central1-kontroll-platform.cloudfunctions.net/savePurchaseOrder \
  -H 'Authorization: Bearer YOUR_FIREBASE_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "companyId": "kontroll-tech-123",
    "userId": "user-abc-456",
    "purchaseOrders": [{
      "purchaseOrder": "4300007025",
      "supplierName": "Test Supplier Inc.",
      "currency": "USD",
      "orderDate": "2025-12-10T10:00:00.000Z",
      "status": "TO BE CONFIRMED",
      "items": [{
        "sku": "TEST-001",
        "description": "Test Product",
        "requiredAmount": 10,
        "confirmQuantity": 10,
        "unitValue": 50.00,
        "totalAmount": 500.00,
        "unit": "PCS"
      }]
    }]
  }'
```
---

## Contacto y Soporte

**Equipo**: Kontroll Tech Colombia SAS  
**Email**: support@kontroll.tech
