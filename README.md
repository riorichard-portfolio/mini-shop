# mini-shop

A Modular Monolith e-commerce backend built in Go, demonstrating **Domain-Driven Design (DDD)**, **Vertical Slice Architecture (VSA)**, **Pure Dependency Injection**, and **Cross-Domain Unit of Work** patterns designed for maintainability and clean microservice extraction.

## Architectural Boundary & Request Flow

```text
[main.go: Pure DI Composition Root]
   ├── Infra Adapters (Fiber, GORM, Validator, Bcrypt, EnvConfig)
   └── Domain Containers + RegisterAPI()
          │
          ▼
┌───────────────────────────────────────────────────────────────────────────┐
│  Infra HTTP Layer (Fiber: logger, recover, timeout, errhandler.go)        │
└─────────────────────────────────────┬─────────────────────────────────────┘
                                      │
         ┌────────────────────────────┼────────────────────────────┐
         ▼                            ▼                            ▼
┌─────────────────┐          ┌─────────────────┐          ┌─────────────────┐
│    customer     │          │      order      │          │     seller      │
│   (VSA Slice)   │          │   (VSA Slice)   │          │   (VSA Slice)   │
└─────────────────┘          └────────┬────────┘          └─────────────────┘
                                      │ (Consumer Interface -> product/service)
                                      ▼
                             ┌─────────────────┐
                             │     product     │
                             │   (VSA Slice)   │
                             └─────────────────┘
```

## Project Structure

Organized by business capabilities (Vertical Slices) rather than horizontal technical layers. Each domain encapsulates its own transport, use case, domain invariants, persistence, and DI container:

```text
internal/
├── customer/               # Customer bounded context
│   ├── dto/                # Anemic request/response transfer objects
│   ├── entity/             # Rich domain entity with encapsulated invariants
│   ├── fiberhttp/          # HTTP handlers, routes, middleware, request/response mapping
│   ├── gormrepo/           # Persistence implementation & DB models
│   ├── jwtprovider/        # Asymmetric JWT token provider
│   ├── usecase/            # Application business logic & consumer interfaces
│   ├── api.go              # HTTP route registration entrypoint (RegisterAPI)
│   └── container.go        # Domain-scoped dependency container
├── order/                  # Order bounded context (includes gormrepo/tx.go UoW)
├── product/                # Product bounded context
│   ├── service/            # Public cross-domain contract & entity orchestration
│   └── ...                 # Same self-contained VSA structure (usecase, entity, etc.)
├── seller/                 # Seller bounded context
├── infra/                  # Shared technical adapters (Fiber, GORM, bcrypt, envconfig, validator)
└── pkg/
    ├── err/bizerr/         # Sentinel & modeled domain errors
    └── helper/fiberhelper/ # HTTP response helpers
```

## Core Design Decisions & Implementation

### 1. Bounded Contexts & Cross-Domain Unit of Work
Domains never access another domain's repository or database models directly. Cross-domain interactions go strictly through explicit service contracts (`internal/product/service`), while `internal/order/usecase` defines its own consumer interfaces—including a `Transaction` interface that coordinates atomic writes across both `order` and `product` without leaking GORM transaction objects:

```go
// internal/order/usecase/usecase.go — Consumer-defined contracts & Cross-Domain UoW
type ProductSvc interface {
	FindByID(ctx context.Context, id string) (productSvc.FindByIDOutput, error)
	DecreaseStock(ctx context.Context, input productSvc.DecreaseStockInput) error
}

type Transaction interface {
	Repo() Repo
	ProductSvc() ProductSvc
	Commit() error
	Rollback() error
}
```

### 2. Rich Domain Entities, Delta Tracking & Anemic DTOs
Business rules and ownership checks are locked inside domain entities using unexported fields, value semantics, and read-only getters—while `dto` structs remain intentionally anemic for transport boundaries. Instead of mutating absolute stock counts in memory, `Product` tracks a `stockToDecr` delta so the repository can execute atomic conditional decrements at the database level:

```go
// internal/product/entity/product.go — Encapsulated invariants & delta tracking
type Product struct {
	id          string
	sellerID    string
	name        string
	stockToDecr int
}

func (p *Product) DecreaseStock(quantity int, sellerID string) error {
	if p.sellerID != sellerID {
		return UnauthorizedSellerErr
	}
	if quantity <= 0 {
		return InvalidQuantityErr
	}
	p.stockToDecr += quantity
	return nil
}
```

```go
// internal/product/service/service.go — Orchestrating entity invariants with atomic persistence
func (s *Service) DecreaseStock(ctx context.Context, input DecreaseStockInput) error {
	product, err := s.repo.FindByID(ctx, input.ID)
	if err != nil {
		return err
	}
	if err := product.DecreaseStock(input.Quantity, input.SellerID); err != nil {
		return err
	}
	isSuccess, err := s.repo.UpdateProductStock(ctx, product)
	if err != nil {
		return err
	}
	if !isSuccess {
		return InsufficientStockErr
	}
	return nil
}
```

### 3. Pure Dependency Injection (Zero Global Singletons)
Every infrastructure adapter and domain slice is wired explicitly inside `main.go` via domain `Container` structs and `RegisterAPI` entrypoints, keeping dependencies transparent and trivially mockable in tests:

```go
// cmd/api/main.go — Explicit composition root
productCont := product.NewContainer(gormDB)
orderCont := order.NewContainer(gormDB)

productUsc := productCont.Usecase()
orderUsc := orderCont.Usecase(productCont.Service)

product.RegisterAPI(fiberApp, productUsc, sellerCont.Middleware.AuthJWT, customerCont.Middleware.AuthJWT)
order.RegisterAPI(fiberApp, orderUsc, sellerCont.Middleware.AuthJWT, customerCont.Middleware.AuthJWT)
```

### 4. Centralized Error Boundary & Production Hardening
Domain sentinel and modeled errors (`pkg/err/bizerr`) propagate cleanly to a unified Fiber error handler (`infra/fiberhttp/errhandler.go`), hardened with request timeouts, panic recovery, and structured logging middlewares.

## Running Locally

```bash
# Configure environment variables and JWT RSA key pairs
cp .env.example .env

# Run the HTTP server
go run main.go
```