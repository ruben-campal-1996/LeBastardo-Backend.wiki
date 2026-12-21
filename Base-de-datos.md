# Base de datos LeBastardo-Food 

## Requisitos
- Base de datos relacional PostgreSQL
- CRUD usuarios con un user admin por default por si se pierde la cuenta administrador
- CRUD categorias tanto de productos como ingredientes
- CRUD productos para la carta
- CRUD ingredientes para la opción: *CREA TU TACO*
- Mesas integradas para hacer seguimiento de orders
- Orders con persistencia histórica (snapshot) para que, cuando se edite un producto o ingrediente, en las facturas se conserve el elemento en sí. (Contemplado para comer en mesa, a recoger/para llevar y a domicilio)
- Servicio de reservas (Pensado para un formulario con: Nombre, teléfono, dirección, cantidad de comensales y nota por si quiere añadir algo el consumidor). No se puede reservar mesas.
- Pasarela de Pago con reintentos (contemplado efectivo o tarjeta)
- Facturación con los datos pertinentes

## Modelo Entidad-Relacion

### Relaciones simplificadas

- USERS_AUTH 1 : 0..1 USERS_DETAILS   
- USERS_ROLE 1 : N USERS_DETAILS   
- CATEGORIES 1 : N PRODUCTS   
- PRODUCTS 1 : N PRODUCT_SIZES   
- INGREDIENT_CATEGORIES 1 : N INGREDIENTS   
- TABLES_STATUS 1 : N TABLES   
- BOOKING_STATUS 1 : N BOOKING   
- TABLES 0..1 : N ORDERS   
- ORDER_TYPE 1 : N ORDERS   
- ORDER_STATUSES 1 : N ORDERS   
- ORDERS 1 : N ORDER_ITEM   
- PRODUCT_SIZES 1 : N ORDER_ITEM   
- ORDER_ITEM 1 : N ORDER_ITEM_INGREDIENT   
- INGREDIENTS 1 : N ORDER_ITEM_INGREDIENT   
- ORDERS 1 : N PAYMENTS   
- PAYMENT_METHOD 1 : N PAYMENTS   
- PAYMENT_STATUSES 1 : N PAYMENTS   
- ORDERS 1 : N INVOICES   

USERS_AUTH se relaciona con USERS_ROLE a través de USERS_DETAILS: cada detalle tiene un rol y un rol puede asignarse a múltiples usuarios.

#### Diagrama

El diagrama representa las relaciones definidas actualmente por las claves de las tablas. Las columnas y sus tipos se detallan en la sección siguiente.

```mermaid
erDiagram
    USERS_AUTH ||--o| USERS_DETAILS : tiene
    USERS_ROLE ||--o{ USERS_DETAILS : asigna

    CATEGORIES ||--o{ PRODUCTS : agrupa
    PRODUCTS ||--o{ PRODUCT_SIZES : ofrece
    INGREDIENT_CATEGORIES ||--o{ INGREDIENTS : agrupa

    TABLES_STATUS ||--o{ TABLES : clasifica
    BOOKING_STATUS ||--o{ BOOKING : clasifica
    TABLES o|--o{ ORDERS : recibe
    ORDER_TYPE ||--o{ ORDERS : clasifica
    ORDER_STATUSES ||--o{ ORDERS : clasifica

    ORDERS ||--o{ ORDER_ITEM : contiene
    PRODUCT_SIZES ||--o{ ORDER_ITEM : identifica
    ORDER_ITEM ||--o{ ORDER_ITEM_INGREDIENT : incluye
    INGREDIENTS ||--o{ ORDER_ITEM_INGREDIENT : identifica

    ORDERS ||--o{ PAYMENTS : registra
    PAYMENT_METHOD ||--o{ PAYMENTS : utiliza
    PAYMENT_STATUSES ||--o{ PAYMENTS : clasifica
    ORDERS ||--o{ INVOICES : genera
```

- Una reserva no está asociada a una mesa ni a un pedido. Una mesa es opcional en el esquema de pedidos; su obligatoriedad para pedidos en local depende del tipo de pedido.
- Las líneas de pedido y sus ingredientes conservan nombres y precios como fotografías históricas independientes del catálogo. Las referencias por identificador siguen existiendo.
- El esquema actual permite varios pagos y varias facturas por pedido. Si solo se admite una factura por pedido, habrá que establecer esa restricción.
- La relación entre autenticación y detalles permite que una cuenta todavía no tenga detalles; cada registro de detalles pertenece a una única cuenta.

## Tablas

---

### USERS_AUTH - Autenticación
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- email VARCHAR(100) NOT NULL UNIQUE
- password_hash TEXT NOT NULL
- must_change_password BOOLEAN NOT NULL DEFAULT false
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- deleted_at TIMESTAMP NULL

### USERS_ROLE - Rol de usuario
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(30) UNIQUE NOT NULL

### USERS_DETAILS - Detalles de cuenta
- id INTEGER PRIMARY KEY FK-> users_auth(id)
- nickname VARCHAR(60) UNIQUE NOT NULL
- avatar_url TEXT NULL
- role_id INTEGER NOT NULL FK-> users_role(id)
- updated_at TIMESTAMP NULL

---

### CATEGORIES - Para productos
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(100) UNIQUE NOT NULL
- image_url TEXT NULL
- status BOOLEAN NOT NULL DEFAULT FALSE

### INGREDIENT_CATEGORIES - Para ingredientes
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(100) UNIQUE NOT NULL
- status BOOLEAN NOT NULL DEFAULT FALSE

### PRODUCTS - Para elaboraciones
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(150) NOT NULL 
- description TEXT
- category_id INTEGER NOT NULL FK-> categories(id)
- image_url TEXT NULL
- status BOOLEAN NOT NULL DEFAULT FALSE

### PRODUCT_SIZES - Para tamaños
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- product_id INTEGER NOT NULL FK-> products(id) 
- size VARCHAR(20) NOT NULL
- price NUMERIC(5,2) NOT NULL

### INGREDIENTS - Para ingredientes
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- ingredient_category_id INTEGER NOT NULL FK-> ingredient_categories(id)
- name VARCHAR(50) NOT NULL UNIQUE
- price NUMERIC(4,2) NOT NULL
- status BOOLEAN NOT NULL DEFAULT false

---

### TABLES - Mesas
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(40) NOT NULL UNIQUE
- diners INTEGER NOT NULL 
- table_status_id INTEGER NOT NULL FK->tables_status(id)

### TABLES_STATUS - Estado de mesas
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

### BOOKING_STATUS - Gestión de reserva
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

### BOOKING - Reservas
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- customer_name VARCHAR(150) NOT NULL
- customer_phone VARCHAR(20) NOT NULL
- address TEXT NOT NULL
- diners INTEGER NOT NULL
- note TEXT NULL
- booking_datetime TIMESTAMP NOT NULL
- status INTEGER NOT NULL FK->booking_status(id)
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- updated_at TIMESTAMP NULL
- deleted_at TIMESTAMP NULL

---

### ORDERS - Pedido
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- table_id INTEGER NULL FK->tables(id)
- customer_name VARCHAR(155) NULL
- customer_phone VARCHAR(20) NULL 
- address TEXT NULL
- note TEXT NULL
- status_id INTEGER NOT NULL FK-> ORDER_STATUSES(id)
- order_type_id INTEGER NOT NULL FK->order_type(id)
- total_amount NUMERIC(6,2)
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP

### ORDER_ITEM - Item de pedido
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- order_id INTEGER NOT NULL FK-> orders(id)
- product_size_id INTEGER NOT NULL FK-> product_sizes(id)
- product_name VARCHAR(150) NOT NULL
- size_name VARCHAR(20) NOT NULL
- quantity INTEGER NOT NULL
- unit_price NUMERIC(5,2) NOT NULL
- subtotal NUMERIC (6,2) NOT NULL

### ORDER_ITEM_INGREDIENT - Item de pedido ingrediente
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- order_item_id INTEGER NOT NULL FK-> order_item(id)
- ingredient_id INTEGER NOT NULL FK-> ingredients(id)
- ingredient_name VARCHAR(50) NOT NULL
- quantity INTEGER NOT NULL 
- unit_price NUMERIC(4,2) NOT NULL

### ORDER_TYPE - Restaurante, a recoger, delivery
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

### ORDER_STATUSES - Estados de Pedido
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

---

### PAYMENT_METHOD - Efectivo o Tarjeta
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

### PAYMENTS - Reintentos de pago
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- order_id INTEGER NOT NULL FK-> orders(id)
- payment_method_id INTEGER NOT NULL FK-> payment_method(id)
- payment_status_id INTEGER NOT NULL FK-> PAYMENT_STATUSES(id)
- amount NUMERIC(6,2) NOT NULL
- transaction_reference TEXT NULL// permitirá almacenar el identificar de la transacción proporcionado por la pasarela de pago.
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- updated_at TIMESTAMP NULL

### PAYMENT_STATUSES - Estado de pago
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- name VARCHAR(50) NOT NULL UNIQUE

### INVOICES - Factura
- id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
- business_name VARCHAR(100) NOT NULL
- address TEXT NOT NULL
- cif VARCHAR(20) NOT NULL
- cp VARCHAR(10) NOT NULL
- order_id INTEGER NOT NULL FK-> orders(id)
- invoice_number VARCHAR(50) NOT NULL UNIQUE
- total_amount NUMERIC(6,2) NOT NULL
- issued_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP