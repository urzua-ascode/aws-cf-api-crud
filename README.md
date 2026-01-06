# API CRUD Serverless con AWS

API REST serverless completamente funcional construida con AWS CloudFormation, que implementa operaciones CRUD (Crear, Leer, Actualizar, Eliminar) para gestionar un inventario simple utilizando servicios nativos de AWS.

## 🏗️ Arquitectura

Este proyecto implementa una arquitectura serverless moderna utilizando los siguientes servicios de AWS:

- **Amazon DynamoDB**: Base de datos NoSQL para almacenar los items del inventario
- **AWS Lambda**: Función serverless que procesa la lógica de negocio
- **Amazon API Gateway**: Punto de entrada HTTP para exponer la API REST
- **AWS IAM**: Gestión de permisos y roles de seguridad
- **AWS CloudFormation**: Infraestructura como código (IaC) para despliegue automatizado

```mermaid
graph LR
    A[Cliente HTTP] --> B[API Gateway]
    B --> C[Lambda Function]
    C --> D[DynamoDB Table]
    E[IAM Role] -.-> C
```

## 📋 Requisitos Previos

- AWS CLI instalado y configurado
- Cuenta de AWS activa
- Permisos para crear recursos de CloudFormation, Lambda, DynamoDB, API Gateway e IAM

## 🚀 Despliegue

### Paso 1: Clonar o descargar el proyecto

```bash
cd /ruta/a/tu/proyecto
```

### Paso 2: Desplegar el stack de CloudFormation

```bash
aws cloudformation deploy \
  --template-file inventory-lab.yaml \
  --stack-name LabInventoryStack \
  --capabilities CAPABILITY_NAMED_IAM
```

> [!NOTE]
> El flag `--capabilities CAPABILITY_NAMED_IAM` es necesario porque el template crea roles de IAM.

### Paso 3: Obtener la URL del API

```bash
aws cloudformation describe-stacks \
  --stack-name LabInventoryStack \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" \
  --output text
```

La URL tendrá el formato:

```
https://{api-id}.execute-api.{region}.amazonaws.com/prod/items
```

## 📡 Uso de la API

### Crear un Item (POST)

```bash
curl -X POST https://TU-API-URL/items \
  -H "Content-Type: application/json" \
  -d '{
    "itemId": "001",
    "name": "Laptop",
    "quantity": 10,
    "price": 999.99
  }'
```

**Respuesta:**

```json
{
  "message": "Item creado",
  "item": {
    "itemId": "001",
    "name": "Laptop",
    "quantity": 10,
    "price": 999.99
  }
}
```

### Listar Todos los Items (GET)

```bash
curl https://TU-API-URL/items
```

**Respuesta:**

```json
[
  {
    "itemId": "001",
    "name": "Laptop",
    "quantity": 10,
    "price": 999.99
  },
  {
    "itemId": "002",
    "name": "Mouse",
    "quantity": 50,
    "price": 25.00
  }
]
```

### Obtener un Item Específico (GET)

```bash
curl "https://TU-API-URL/items?itemId=001"
```

**Respuesta:**

```json
{
  "itemId": "001",
  "name": "Laptop",
  "quantity": 10,
  "price": 999.99
}
```

### Eliminar un Item (DELETE)

```bash
curl -X DELETE "https://TU-API-URL/items?itemId=001"
```

**Respuesta:**

```json
{
  "message": "Item eliminado"
}
```

## 🔧 Recursos Creados

El stack de CloudFormation crea los siguientes recursos:

| Recurso | Nombre Lógico | Descripción |
|---------|---------------|-------------|
| DynamoDB Table | `InventoryTable` | Tabla `SimpleInventory` con clave de partición `itemId` |
| Lambda Function | `InventoryFunction` | Función Python 3.9 que maneja las operaciones CRUD |
| IAM Role | `LambdaExecutionRole` | Rol con permisos para DynamoDB y CloudWatch Logs |
| API Gateway | `InventoryApi` | API REST con endpoint `/items` |
| API Deployment | `ApiDeployment` | Despliegue en stage `prod` |

## 🛡️ Seguridad

- **Principio de Mínimo Privilegio**: El rol de IAM solo tiene permisos específicos para DynamoDB y CloudWatch Logs
- **Sin Autenticación**: Esta es una API de demostración sin autenticación. Para producción, considera implementar:
  - Amazon Cognito
  - API Keys
  - AWS IAM Authorization
  - Lambda Authorizers

> [!WARNING]
> Esta API no tiene autenticación configurada. Cualquier persona con la URL puede acceder a los datos.

## 📊 Monitoreo

### Ver Logs de Lambda

```bash
aws logs tail /aws/lambda/LabInventoryStack-InventoryFunction-XXXXX --follow
```

### Métricas en CloudWatch

Puedes monitorear las siguientes métricas en la consola de CloudWatch:

- Invocaciones de Lambda
- Errores y throttling
- Latencia de API Gateway
- Consumo de DynamoDB (lecturas/escrituras)

## 🧹 Limpieza de Recursos

Para eliminar todos los recursos creados y evitar cargos:

```bash
aws cloudformation delete-stack --stack-name LabInventoryStack
```

> [!CAUTION]
> Esto eliminará permanentemente la tabla de DynamoDB y todos los datos almacenados.

## 💰 Costos

Este proyecto utiliza servicios con capa gratuita de AWS:

- **Lambda**: 1M de invocaciones gratis/mes
- **DynamoDB**: 25 GB de almacenamiento + 25 RCU/WCU gratis
- **API Gateway**: 1M de llamadas API gratis/mes (primeros 12 meses)

## 🔄 Actualizaciones

Para actualizar el stack después de modificar el template:

```bash
aws cloudformation deploy \
  --template-file inventory-lab.yaml \
  --stack-name LabInventoryStack \
  --capabilities CAPABILITY_NAMED_IAM
```

## 📝 Estructura del Proyecto

```
aws-cf-api-crud/
├── inventory-lab.yaml    # Template de CloudFormation
└── README.md            # Este archivo
```

## 🐛 Solución de Problemas

### Error: "Stack already exists"

Si el stack ya existe, usa el comando de actualización o elimínalo primero.

### Error: "User is not authorized to perform: iam:CreateRole"

Asegúrate de tener permisos de IAM o contacta a tu administrador de AWS.

### La API devuelve 502 Bad Gateway

Revisa los logs de CloudWatch de la función Lambda para identificar errores.

## 📚 Recursos Adicionales

- [Documentación de AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [Documentación de DynamoDB](https://docs.aws.amazon.com/dynamodb/)
- [Documentación de API Gateway](https://docs.aws.amazon.com/apigateway/)
- [AWS CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html)

## 📄 Licencia

Este proyecto es de código abierto y está disponible para fines educativos.

---

**Desarrollado con ❤️ usando AWS Serverless**
