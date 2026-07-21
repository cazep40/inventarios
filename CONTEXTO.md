# CONTEXTO - Sistema de Inventarios

## Estado del Proyecto

| Aspecto | Detalle |
|---|---|
| **Nombre** | inventarios |
| **Framework** | Next.js 16.2.10 (App Router) |
| **React** | 19.2.4 |
| **TypeScript** | ^5 (strict mode) |
| **CSS** | Tailwind CSS v4 |
| **ORM** | Prisma 7.9.0 |
| **Base de datos** | PostgreSQL (Neon) |

---

## Dependencias Instaladas

```json
{
  "dependencies": {
    "@prisma/client": "^7.9.0",
    "next": "16.2.10",
    "react": "19.2.4",
    "react-dom": "19.2.4"
  },
  "devDependencies": {
    "prisma": "^7.9.0",
    "typescript": "^5",
    "tailwindcss": "^4",
    "eslint": "^9",
    "eslint-config-next": "16.2.10"
  }
}
```

---

## Configuración de Prisma 7

### Diferencias importantes con Prisma 6

| Aspecto | Prisma 6 | Prisma 7 |
|---|---|---|
| **Generador** | `prisma-client-js` | `prisma-client` (TypeScript nativo) |
| **URL de BD** | En `schema.prisma` | En `prisma.config.ts` |
| **Variables de entorno** | Carga automática de `.env` | Carga explícita con `dotenv/config` |
| **Output del cliente** | `node_modules/.prisma/client` | `app/generated/prisma` |

### Archivos de configuración

**`prisma.config.ts`**
```typescript
import "dotenv/config";
import { defineConfig } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: process.env["DATABASE_URL"],
  },
});
```

**`.env`**
```
DATABASE_URL="postgresql://neondb_owner:npg_McZIevap2y6q@ep-sparkling-snow-aczbrz5r-pooler.sa-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require"
```

---

## Schema de Base de Datos

**`prisma/schema.prisma`**
```prisma
generator client {
  provider = "prisma-client"
  output   = "../app/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model Productos {
  id          Int        @id @default(autoincrement())
  nombre      String     @db.VarChar(255)
  precio      Float
  stock       Int
  categoriaId Int
  proveedorId Int
  categoria   Categorias @relation(fields: [categoriaId], references: [id])
  proveedor   Proveedores @relation(fields: [proveedorId], references: [id])
}

model Categorias {
  id        Int        @id @default(autoincrement())
  nombre    String     @db.VarChar(255)
  productos Productos[]
}

model Proveedores {
  id        Int        @id @default(autoincrement())
  nombre    String     @db.VarChar(255)
  ruc       String     @db.VarChar(11)
  email     String     @db.VarChar(255)
  productos Productos[]
}
```

### Tablas creadas

| Tabla | Columnas | Relaciones |
|---|---|---|
| **Productos** | id, nombre, precio, stock, categoriaId, proveedorId | → Categorias, → Proveedores |
| **Categorias** | id, nombre | ← Productos |
| **Proveedores** | id, nombre, ruc, email | ← Productos |

### Diagrama de relaciones

```
Productos ──┬──► Categorias (categoriaId → id)
            └──► Proveedores (proveedorId → id)
```

---

## Migraciones ejecutadas

1. `20260720224906_init` - Creación inicial de tabla Productos
2. `20260720232959_add_categorias_proveedores` - Tablas Categorias y Proveedores + relaciones

---

## Cómo importar el cliente Prisma

```typescript
import { PrismaClient } from '@/app/generated/prisma'

const prisma = new PrismaClient()
```

---

## Estructura de archivos del proyecto

```
inventarios/
├── app/
│   ├── generated/
│   │   └── prisma/          # Cliente Prisma 7 generado
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── prisma/
│   ├── migrations/
│   │   ├── 20260720224906_init/
│   │   └── 20260720232959_add_categorias_proveedores/
│   └── schema.prisma
├── prisma.config.ts
├── .env
├── package.json
├── tsconfig.json
└── next.config.ts
```

---

## Próximos pasos

1. Crear API routes para CRUD de Productos, Categorías y Proveedores
2. Crear archivo `lib/prisma.ts` para instanciar el cliente de forma centralizada
3. Crear frontend para el sistema de inventarios

---

## Comandos útiles

```bash
# Generar cliente Prisma
npx prisma generate

# Ejecutar migraciones
npx prisma migrate dev --name <nombre_migracion>

# Aplicar migraciones en producción
npx prisma migrate deploy

# Abrir Prisma Studio (GUI para ver datos)
npx prisma studio

# Sincronizar schema con BD existente
npx prisma db pull
```

---

*Última actualización: 20 de julio de 2026*
