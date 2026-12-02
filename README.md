# MOBILE_FINAL

Backend API cho nền tảng D2C F&B, xây dựng bằng FastAPI. Dự án chạy được bằng Docker trong vài lệnh, hoặc chạy trực tiếp bằng Python 3.13.

## 1. Chạy nhanh bằng Docker (khuyến nghị)

### Yêu cầu

- Docker Engine và Docker Compose plugin (`docker compose version`).
- Cổng `8000` trên máy host chưa bị chiếm. Nếu bị chiếm, đổi mapping trong `docker-compose.yml`, ví dụ `"8080:8000"` rồi truy cập `http://localhost:8080`.

### Khởi động

```bash
docker compose up --build
```

Lệnh này sẽ build image, tạo volume `app-data`, chạy `alembic upgrade head` rồi khởi động API tại `http://localhost:8000`.

Nếu muốn chạy nền:

```bash
docker compose up --build -d
docker compose ps
```

Service `api` sẽ chuyển sang trạng thái `healthy` khi healthcheck gọi `GET /health` thành công.

### Kiểm tra

```bash
curl -fsS http://localhost:8000/health
curl -fsS http://localhost:8000/health/ready
curl -fsS -o /dev/null -w "%{http_code}\n" http://localhost:8000/docs
curl -fsS http://localhost:8000/v1/ping/
```

Kết quả mong đợi:

- `/health` → `{"status":"ok"}`
- `/health/ready` → `{"status":"ready"}`
- `/docs` → `200`
- `/v1/ping/` → `200`

Giao diện Swagger UI: <http://localhost:8000/docs>  
ReDoc: <http://localhost:8000/redoc>  
OpenAPI JSON: <http://localhost:8000/openapi.json>

> `/docs`, `/redoc` và `/openapi.json` luôn bật, kể cả khi `DEBUG=false`.

### Dừng và khởi động lại

```bash
docker compose logs -f api          # xem log
docker compose restart api          # khởi động lại service
docker compose down                 # dừng container, GIỮ dữ liệu trong volume
docker compose up -d                # chạy lại sau khi down
docker compose down -v              # dừng và XÓA volume (mất dữ liệu SQLite)
```

Dữ liệu SQLite nằm tại `/data/app.db` bên trong named volume `app-data`, nên vẫn tồn tại sau `docker compose down` thông thường. Chỉ `docker compose down -v` mới xóa dữ liệu.

### Kiểm tra migration và database

```bash
docker compose exec api alembic current
docker compose exec api ls -l /data/app.db
```

Revision mong đợi là `ca63adc51b03 (head)`. Container tự chạy `alembic upgrade head` trước khi uvicorn nhận request; không cần gọi `init_db()` thủ công và không nên chạy cả hai cách trên cùng một database.

## 2. Cấu hình

Các biến môi trường được đặt trong block `environment` của `docker-compose.yml`:

| Biến | Giá trị mặc định trong compose | Ý nghĩa |
| --- | --- | --- |
| `DEBUG` | `false` | Tắt reload trong container |
| `HOST` | `0.0.0.0` | Bind địa chỉ cho uvicorn |
| `PORT` | `8000` | Cổng bên trong container |
| `DATABASE_URL` | `sqlite+aiosqlite:////data/app.db` | Đường dẫn tuyệt đối tới file SQLite trong volume |

Bốn dấu `/` trong `sqlite+aiosqlite:////data/app.db` là cú pháp URL cho đường dẫn tuyệt đối `/data/app.db`.

Một số biến khác cũng có thể thêm vào `environment` nếu cần:

```yaml
environment:
  ENVIRONMENT: "production"
  CORS_ORIGINS: '["https://your-frontend.example.com"]'
  CORS_ALLOW_CREDENTIALS: "false"
  ACCESS_TOKEN_EXPIRE_MINUTES: "30"
  REFRESH_TOKEN_EXPIRE_DAYS: "7"
```

Lưu ý:

- `.env` ở máy host **không được copy vào image** nhờ `.dockerignore`. Nếu muốn dùng file env, thêm `env_file: .env` vào service `api` trong `docker-compose.yml`.
- `CORS_ORIGINS` là danh sách JSON. Cấu hình mặc định `["*"]` cùng `CORS_ALLOW_CREDENTIALS=true` không được trình duyệt chấp nhận; hãy khai báo origin cụ thể khi deploy thật.
- `get_settings()` trong `app/config/settings.py` hiện truyền cứng `secret_key`, nên biến môi trường `SECRET_KEY` chưa có tác dụng với ứng dụng. Cần sửa hàm này trước khi dùng secret thật.
- Image chỉ cài dependency runtime từ `pyproject.toml`, không cài extra `dev`.
- Nếu đổi `PORT`, nhớ đổi cả mapping cổng host trong `ports`.
- Nếu chuyển sang Postgres/MySQL, cần thêm driver async tương ứng (ví dụ `asyncpg` hoặc `psycopg[binary]`) vào dependency trước khi đổi `DATABASE_URL`.

## 3. Chạy local không dùng Docker

Yêu cầu Python 3.13 trở lên.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
alembic upgrade head
uvicorn app.main:app --reload
```

Chạy test:

```bash
pytest
```

Mặc định local dùng `sqlite+aiosqlite:///./app.db`, tức file `app.db` ở thư mục hiện tại. Có thể ghi đè bằng biến môi trường `DATABASE_URL` hoặc file `.env`.

## 4. Cấu trúc file Docker

- `Dockerfile`: base `python:3.13-slim`, chạy ứng dụng với user không phải root, tự migration rồi `exec uvicorn`.
- `.dockerignore`: loại `.env`, database, cache, test và các file không cần thiết khỏi build context.
- `docker-compose.yml`: cấu hình cổng, biến môi trường, volume `app-data` và healthcheck.

Để kiểm tra cấu hình compose trước khi build:

```bash
docker compose config
```


## Use Case Diagram

```mermaid
flowchart LR
    Customer([Customer])
    Merchant([Merchant])
    DP([Delivery Partner])

    subgraph Platform["D2C F&B Platform"]
        subgraph Customer_Functions["Customer Functions"]
            UC1["Browse & Customize Item"]
            UC2["Checkout & Real-time Shipping"]
            UC5["Tracking & Post-purchase"]
            UC6["Account Management"]
            UC8["Review & Rating"]
        end

        subgraph Merchant_Functions["Merchant Functions"]
            UC3["Merchant Order Processing"]
            UC7["Menu Management"]
        end

        subgraph System_Services["System Services"]
            UC4["Automated Delivery Dispatch"]
            UC9["Notification Management"]
            UC10["Payment Processing"]
        end

        subgraph Optional_Functions["Optional Functions"]
            P1["Apply Promotion"]
            P2["Apply Discount Code"]
            R1["Write Review"]
            R2["Reorder"]
        end
    end

    Customer --> UC1
    Customer --> UC2
    Customer --> UC5
    Customer --> UC6
    Customer --> UC9

    Merchant --> UC3
    Merchant --> UC7
    Merchant --> UC9

    DP --> UC4
    DP --> UC9

    UC1 -.->|include| UC6
    UC2 -.->|include| UC6
    UC3 -.->|include| UC6
    UC4 -.->|include| UC6
    UC5 -.->|include| UC6

    UC3 -.->|include| UC7
    UC5 -.->|include| UC8

    UC1 -.->|include| UC9
    UC2 -.->|include| UC9
    UC5 -.->|include| UC9

    UC2 -.->|include| UC10

    P1 -.->|extend| UC2
    P2 -.->|extend| UC2
    R1 -.->|extend| UC5
    R2 -.->|extend| UC5
```


## System Architecture

```mermaid
direction LR
flowchart TB
    subgraph Frontend["Frontend Layer"]
        direction LR
        Android["Android App (Compose)"]
        RestClient["REST API Client"]
        SSEClient["SSE Client"]

        Android --> RestClient
        Android --> SSEClient
    end

    subgraph API["API Layer"]
        direction LR
        Controllers["FastAPI Controllers"]
        Auth["Authentication Middleware"]
        Validation["Request Validation"]

        Controllers --> Auth
        Controllers --> Validation
    end

    subgraph Services["Service Layer"]
        direction LR
        OrderSvc["Order Service"]
        DeliverySvc["Delivery Service"]
        PaymentSvc["Payment Service"]
        NotifSvc["Notification Service"]
        ReviewSvc["Review Service"]
        AuthSvc["Auth Service"]
    end

    subgraph Adapters["Adapter Layer"]
        direction LR
        DeliveryAdapter["Delivery Adapter<br/>(Mock / AhaMove / Lalamove)"]
        PaymentAdapter["Payment Adapter<br/>(Mock / MoMo / VNPay)"]
        NotifAdapter["Notification Adapter<br/>(Mock / HTTP)"]
    end

    subgraph Data["Data Layer"]
        direction LR
        Repo["Repository Pattern"]
        ORM["ORM Models<br/>(SQLAlchemy 2.0 async)"]
        DB[("PostgreSQL")]
    end

    RestClient --> Controllers
    SSEClient --> Controllers

    Auth --> AuthSvc

    Validation --> OrderSvc
    Validation --> DeliverySvc
    Validation --> PaymentSvc
    Validation --> ReviewSvc

    OrderSvc --> DeliverySvc
    OrderSvc --> PaymentSvc

    DeliverySvc --> DeliveryAdapter
    PaymentSvc --> PaymentAdapter
    NotifSvc --> NotifAdapter

    OrderSvc --> Repo
    DeliverySvc --> Repo
    PaymentSvc --> Repo
    ReviewSvc --> Repo
    AuthSvc --> Repo

    Repo --> ORM
    ORM --> DB

    OrderSvc --> NotifSvc
    DeliverySvc --> NotifSvc
    NotifSvc --> SSEClient

    DB -.-> Note["Value Objects:<br/>Address, Money, PhoneNumber<br/><br/>Persisted as JSONB columns<br/>via SQLAlchemy TypeDecorator"]
```

## Entity Relationship Diagram (ERD)

```mermaid
erDiagram
direction LR
    users {
        UUID id PK
        String email
        String phone
        String full_name
        String password_hash
        UserRole role
        Boolean is_active
        String avatar_url
        DateTime last_login_at
    }

    restaurants {
        UUID id PK
        UUID owner_id FK
        String name
        Text description
        Address address
        String phone
        String email
        String logo_url
        String cover_image_url
        Boolean is_active
        String opening_time
        String closing_time
        Money min_order_amount
        Money delivery_fee
        Decimal delivery_radius_km
        Decimal rating
        Integer total_reviews
        RestaurantStatus status
        DateTime busy_until
        Text weekly_schedule
        Text custom_schedules
    }

    categories {
        UUID id PK
        UUID restaurant_id FK
        String name
        Text description
        String image_url
        Integer display_order
        Boolean is_active
    }

    menu_items {
        UUID id PK
        UUID restaurant_id FK
        UUID category_id FK
        String name
        Text description
        Money price
        Money original_price
        String image_url
        MenuItemStatus status
        Boolean is_vegetarian
        Boolean is_vegan
        Boolean is_spicy
        Integer preparation_time_minutes
        Integer calories
        Text allergens
        Integer display_order
    }

    promotions {
        UUID id PK
        UUID restaurant_id FK
        String name
        Text description
        PromotionType type
        Decimal value
        Money min_order_amount
        Money max_discount_amount
        Integer usage_limit
        Integer usage_count
        Integer user_usage_limit
        DateTime start_at
        DateTime end_at
        Boolean is_active
        Text applicable_menu_item_ids
        Text applicable_category_ids
    }

    orders {
        UUID id PK
        UUID customer_id FK
        UUID restaurant_id FK
        OrderStatus status
        Money subtotal
        Money delivery_fee
        Money discount_amount
        Money total_amount
        UUID promotion_id FK
        String promotion_code
        DeliveryProvider delivery_provider
        Address address
        Text customer_note
        Text restaurant_note
        Integer estimated_preparation_time_minutes
        DateTime confirmed_at
        DateTime ready_at
        DateTime dispatched_at
        DateTime delivered_at
        DateTime cancelled_at
        Text cancellation_reason
    }

    order_items {
        UUID id PK
        UUID order_id FK
        UUID menu_item_id FK
        String menu_item_name
        Money menu_item_price
        Integer quantity
        Text note
        Text allergens
        Money subtotal
    }

    payments {
        UUID id PK
        UUID order_id FK
        Money amount
        PaymentStatus status
        String provider
        String provider_transaction_id
        Text provider_response
        DateTime paid_at
        DateTime failed_at
        Text failure_reason
    }

    deliveries {
        UUID id PK
        UUID order_id FK
        DeliveryProvider provider
        String provider_order_id
        DeliveryStatus status
        String driver_name
        String driver_phone
        String driver_vehicle
        String driver_license_plate
        Address pickup_address
        Address dropoff_address
        Decimal distance_km
        Integer estimated_duration_minutes
        Money fee
        DateTime assigned_at
        DateTime picked_up_at
        DateTime delivered_at
        DateTime failed_at
        Text failure_reason
        String tracking_url
    }

    reviews {
        UUID id PK
        UUID customer_id FK
        UUID restaurant_id FK
        UUID order_id FK
        Integer rating
        Text comment
        Text images
        Boolean is_verified
    }

    modifier_groups {
        UUID id PK
        UUID menu_item_id FK
        String name
        Integer min_selection
        Integer max_selection
        Integer display_order
    }

    modifiers {
        UUID id PK
        UUID group_id FK
        String name
        Money price
    }

    order_item_modifiers {
        UUID id PK
        UUID order_item_id FK
        UUID modifier_id FK
    }

    users ||--o{ restaurants : owns
    users ||--o{ orders : places
    users ||--o{ reviews : writes

    restaurants ||--o{ categories : has
    restaurants ||--o{ menu_items : offers
    restaurants ||--o{ promotions : creates
    restaurants ||--o{ orders : receives
    restaurants ||--o{ reviews : gets

    categories ||--o{ menu_items : contains

    menu_items ||--o{ order_items : included_in
    menu_items ||--o{ modifier_groups : has

    promotions ||--o{ orders : applied_to

    orders ||--o{ order_items : contains
    orders ||--|| payments : has
    orders ||--|| deliveries : has
    orders ||--|| reviews : receives

    modifier_groups ||--o{ modifiers : contains
    order_items ||--o{ order_item_modifiers : has
    modifiers ||--o{ order_item_modifiers : selected_as
```
