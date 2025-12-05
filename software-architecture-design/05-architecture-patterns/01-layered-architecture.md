# Chương 11: Layered Architecture

## 11.1 Tổng quan

**Layered Architecture** (N-tier Architecture) là pattern phổ biến nhất để tổ chức code thành các lớp có trách nhiệm riêng biệt.

```
┌─────────────────────────────────────────────────────────────────┐
│                    LAYERED ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│    ┌───────────────────────────────────────────────────────┐    │
│    │              PRESENTATION LAYER                        │    │
│    │         (Controllers, Views, APIs, UI)                 │    │
│    └─────────────────────────┬─────────────────────────────┘    │
│                              │                                  │
│                              ▼                                  │
│    ┌───────────────────────────────────────────────────────┐    │
│    │              BUSINESS LAYER                            │    │
│    │         (Services, Domain Logic, Rules)                │    │
│    └─────────────────────────┬─────────────────────────────┘    │
│                              │                                  │
│                              ▼                                  │
│    ┌───────────────────────────────────────────────────────┐    │
│    │              DATA ACCESS LAYER                         │    │
│    │         (Repositories, ORM, Data Mappers)              │    │
│    └─────────────────────────┬─────────────────────────────┘    │
│                              │                                  │
│                              ▼                                  │
│    ┌───────────────────────────────────────────────────────┐    │
│    │              DATABASE LAYER                            │    │
│    │         (SQL Server, PostgreSQL, MongoDB)              │    │
│    └───────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 11.2 Các Layer và Trách nhiệm

### Presentation Layer
```
Trách nhiệm:
├── Nhận input từ user
├── Validate input (basic validation)
├── Gọi Business Layer
├── Format và display output
└── Handle UI state

Components:
├── Controllers (MVC/Web API)
├── Views (Razor, React, Angular)
├── ViewModels/DTOs
├── Filters & Middleware
└── API endpoints
```

### Business Layer (Application/Service Layer)
```
Trách nhiệm:
├── Implement business logic
├── Enforce business rules
├── Coordinate workflow
├── Transaction management
└── Authorization logic

Components:
├── Services
├── Domain Models
├── Business Rules/Validators
├── Domain Events
└── Application Services
```

### Data Access Layer
```
Trách nhiệm:
├── Abstract data storage
├── CRUD operations
├── Query optimization
├── Data mapping
└── Connection management

Components:
├── Repositories
├── DbContext (EF Core)
├── Unit of Work
├── Query Objects
└── Data Mappers
```

## 11.3 Implementation trong .NET

### Project Structure

```
Solution/
├── src/
│   ├── MyApp.Web/                    # Presentation Layer
│   │   ├── Controllers/
│   │   ├── Views/
│   │   ├── Models/                   # ViewModels
│   │   ├── Filters/
│   │   └── Program.cs
│   │
│   ├── MyApp.Business/               # Business Layer
│   │   ├── Services/
│   │   ├── Interfaces/
│   │   ├── DTOs/
│   │   └── Validators/
│   │
│   ├── MyApp.Data/                   # Data Access Layer
│   │   ├── Repositories/
│   │   ├── Context/
│   │   ├── Entities/
│   │   └── Migrations/
│   │
│   └── MyApp.Common/                 # Shared utilities
│       ├── Exceptions/
│       ├── Extensions/
│       └── Helpers/
│
└── tests/
    ├── MyApp.Business.Tests/
    └── MyApp.Data.Tests/
```

### Layer Implementation

```csharp
// ==================== DATA ACCESS LAYER ====================

// Entity
namespace MyApp.Data.Entities;

public class ProductEntity
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }
    public int CategoryId { get; set; }
    public CategoryEntity Category { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

// DbContext
namespace MyApp.Data.Context;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) 
        : base(options) { }
    
    public DbSet<ProductEntity> Products { get; set; }
    public DbSet<CategoryEntity> Categories { get; set; }
    public DbSet<OrderEntity> Orders { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}

// Repository Interface
namespace MyApp.Data.Repositories;

public interface IProductRepository
{
    Task<ProductEntity> GetByIdAsync(int id);
    Task<IEnumerable<ProductEntity>> GetAllAsync();
    Task<IEnumerable<ProductEntity>> GetByCategoryAsync(int categoryId);
    Task<ProductEntity> AddAsync(ProductEntity product);
    Task UpdateAsync(ProductEntity product);
    Task DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}

// Repository Implementation
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    
    public ProductRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<ProductEntity> GetByIdAsync(int id)
    {
        return await _context.Products
            .Include(p => p.Category)
            .FirstOrDefaultAsync(p => p.Id == id);
    }
    
    public async Task<IEnumerable<ProductEntity>> GetAllAsync()
    {
        return await _context.Products
            .Include(p => p.Category)
            .ToListAsync();
    }
    
    public async Task<IEnumerable<ProductEntity>> GetByCategoryAsync(int categoryId)
    {
        return await _context.Products
            .Where(p => p.CategoryId == categoryId)
            .Include(p => p.Category)
            .ToListAsync();
    }
    
    public async Task<ProductEntity> AddAsync(ProductEntity product)
    {
        product.CreatedAt = DateTime.UtcNow;
        await _context.Products.AddAsync(product);
        await _context.SaveChangesAsync();
        return product;
    }
    
    public async Task UpdateAsync(ProductEntity product)
    {
        product.UpdatedAt = DateTime.UtcNow;
        _context.Products.Update(product);
        await _context.SaveChangesAsync();
    }
    
    public async Task DeleteAsync(int id)
    {
        var product = await GetByIdAsync(id);
        if (product != null)
        {
            _context.Products.Remove(product);
            await _context.SaveChangesAsync();
        }
    }
    
    public async Task<bool> ExistsAsync(int id)
    {
        return await _context.Products.AnyAsync(p => p.Id == id);
    }
}
```

```csharp
// ==================== BUSINESS LAYER ====================

// DTOs
namespace MyApp.Business.DTOs;

public record ProductDto(
    int Id,
    string Name,
    string Description,
    decimal Price,
    int StockQuantity,
    string CategoryName
);

public record CreateProductDto(
    string Name,
    string Description,
    decimal Price,
    int StockQuantity,
    int CategoryId
);

public record UpdateProductDto(
    string Name,
    string Description,
    decimal Price,
    int StockQuantity
);

// Service Interface
namespace MyApp.Business.Interfaces;

public interface IProductService
{
    Task<ProductDto> GetByIdAsync(int id);
    Task<IEnumerable<ProductDto>> GetAllAsync();
    Task<IEnumerable<ProductDto>> GetByCategoryAsync(int categoryId);
    Task<ProductDto> CreateAsync(CreateProductDto dto);
    Task<ProductDto> UpdateAsync(int id, UpdateProductDto dto);
    Task DeleteAsync(int id);
}

// Service Implementation
namespace MyApp.Business.Services;

public class ProductService : IProductService
{
    private readonly IProductRepository _productRepository;
    private readonly ICategoryRepository _categoryRepository;
    private readonly IValidator<CreateProductDto> _createValidator;
    private readonly ILogger<ProductService> _logger;
    
    public ProductService(
        IProductRepository productRepository,
        ICategoryRepository categoryRepository,
        IValidator<CreateProductDto> createValidator,
        ILogger<ProductService> logger)
    {
        _productRepository = productRepository;
        _categoryRepository = categoryRepository;
        _createValidator = createValidator;
        _logger = logger;
    }
    
    public async Task<ProductDto> GetByIdAsync(int id)
    {
        var product = await _productRepository.GetByIdAsync(id);
        
        if (product == null)
        {
            throw new NotFoundException($"Product with ID {id} not found");
        }
        
        return MapToDto(product);
    }
    
    public async Task<IEnumerable<ProductDto>> GetAllAsync()
    {
        var products = await _productRepository.GetAllAsync();
        return products.Select(MapToDto);
    }
    
    public async Task<IEnumerable<ProductDto>> GetByCategoryAsync(int categoryId)
    {
        // Business rule: verify category exists
        if (!await _categoryRepository.ExistsAsync(categoryId))
        {
            throw new NotFoundException($"Category with ID {categoryId} not found");
        }
        
        var products = await _productRepository.GetByCategoryAsync(categoryId);
        return products.Select(MapToDto);
    }
    
    public async Task<ProductDto> CreateAsync(CreateProductDto dto)
    {
        // Validation
        var validationResult = await _createValidator.ValidateAsync(dto);
        if (!validationResult.IsValid)
        {
            throw new ValidationException(validationResult.Errors);
        }
        
        // Business rule: verify category exists
        if (!await _categoryRepository.ExistsAsync(dto.CategoryId))
        {
            throw new BusinessException($"Category with ID {dto.CategoryId} not found");
        }
        
        // Business rule: price must be positive
        if (dto.Price <= 0)
        {
            throw new BusinessException("Price must be greater than zero");
        }
        
        var entity = new ProductEntity
        {
            Name = dto.Name,
            Description = dto.Description,
            Price = dto.Price,
            StockQuantity = dto.StockQuantity,
            CategoryId = dto.CategoryId
        };
        
        var created = await _productRepository.AddAsync(entity);
        
        _logger.LogInformation("Product {ProductId} created: {ProductName}", 
            created.Id, created.Name);
        
        // Reload to get category
        return await GetByIdAsync(created.Id);
    }
    
    public async Task<ProductDto> UpdateAsync(int id, UpdateProductDto dto)
    {
        var product = await _productRepository.GetByIdAsync(id);
        
        if (product == null)
        {
            throw new NotFoundException($"Product with ID {id} not found");
        }
        
        // Update fields
        product.Name = dto.Name;
        product.Description = dto.Description;
        product.Price = dto.Price;
        product.StockQuantity = dto.StockQuantity;
        
        await _productRepository.UpdateAsync(product);
        
        _logger.LogInformation("Product {ProductId} updated", id);
        
        return MapToDto(product);
    }
    
    public async Task DeleteAsync(int id)
    {
        if (!await _productRepository.ExistsAsync(id))
        {
            throw new NotFoundException($"Product with ID {id} not found");
        }
        
        await _productRepository.DeleteAsync(id);
        
        _logger.LogInformation("Product {ProductId} deleted", id);
    }
    
    private static ProductDto MapToDto(ProductEntity entity)
    {
        return new ProductDto(
            entity.Id,
            entity.Name,
            entity.Description,
            entity.Price,
            entity.StockQuantity,
            entity.Category?.Name ?? "Unknown"
        );
    }
}
```

```csharp
// ==================== PRESENTATION LAYER ====================

// API Controller
namespace MyApp.Web.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly ILogger<ProductsController> _logger;
    
    public ProductsController(
        IProductService productService,
        ILogger<ProductsController> logger)
    {
        _productService = productService;
        _logger = logger;
    }
    
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
    {
        var products = await _productService.GetAllAsync();
        return Ok(products);
    }
    
    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> GetById(int id)
    {
        try
        {
            var product = await _productService.GetByIdAsync(id);
            return Ok(product);
        }
        catch (NotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }
    
    [HttpGet("category/{categoryId:int}")]
    public async Task<ActionResult<IEnumerable<ProductDto>>> GetByCategory(int categoryId)
    {
        try
        {
            var products = await _productService.GetByCategoryAsync(categoryId);
            return Ok(products);
        }
        catch (NotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }
    
    [HttpPost]
    public async Task<ActionResult<ProductDto>> Create([FromBody] CreateProductDto dto)
    {
        try
        {
            var product = await _productService.CreateAsync(dto);
            return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
        }
        catch (ValidationException ex)
        {
            return BadRequest(ex.Errors);
        }
        catch (BusinessException ex)
        {
            return BadRequest(ex.Message);
        }
    }
    
    [HttpPut("{id:int}")]
    public async Task<ActionResult<ProductDto>> Update(int id, [FromBody] UpdateProductDto dto)
    {
        try
        {
            var product = await _productService.UpdateAsync(id, dto);
            return Ok(product);
        }
        catch (NotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }
    
    [HttpDelete("{id:int}")]
    public async Task<ActionResult> Delete(int id)
    {
        try
        {
            await _productService.DeleteAsync(id);
            return NoContent();
        }
        catch (NotFoundException ex)
        {
            return NotFound(ex.Message);
        }
    }
}
```

```csharp
// ==================== DEPENDENCY INJECTION SETUP ====================

// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Data Access Layer
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<ICategoryRepository, CategoryRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();

// Business Layer
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<ICategoryService, CategoryService>();
builder.Services.AddScoped<IOrderService, OrderService>();

// Validators
builder.Services.AddValidatorsFromAssemblyContaining<CreateProductDtoValidator>();

// Presentation Layer
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
```

## 11.4 Layer Communication Rules

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPENDENCY RULES                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ✅ ALLOWED:                                                   │
│   ┌──────────────┐                                              │
│   │ Presentation │──▶ Business                                  │
│   └──────────────┘                                              │
│                                                                 │
│   ┌──────────────┐                                              │
│   │   Business   │──▶ Data Access                               │
│   └──────────────┘                                              │
│                                                                 │
│   ❌ NOT ALLOWED:                                               │
│   ┌──────────────┐                                              │
│   │ Presentation │──▶ Data Access (Skip layer)                  │
│   └──────────────┘                                              │
│                                                                 │
│   ┌──────────────┐                                              │
│   │   Business   │──▶ Presentation (Reverse dependency)         │
│   └──────────────┘                                              │
│                                                                 │
│   ┌──────────────┐                                              │
│   │ Data Access  │──▶ Business (Reverse dependency)             │
│   └──────────────┘                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 11.5 Pros and Cons

### Advantages ✅

| Advantage | Description |
|-----------|-------------|
| Separation of Concerns | Mỗi layer có trách nhiệm riêng |
| Testability | Dễ unit test từng layer |
| Maintainability | Thay đổi một layer không ảnh hưởng layer khác |
| Team Organization | Các team có thể làm việc độc lập |
| Reusability | Business layer có thể reuse cho nhiều UI |
| Understandable | Pattern phổ biến, dễ hiểu |

### Disadvantages ❌

| Disadvantage | Description |
|--------------|-------------|
| Performance | Mỗi request phải đi qua tất cả layers |
| Monolithic tendency | Dễ trở thành monolith lớn |
| Tight coupling | Layers vẫn có thể bị coupled |
| Over-engineering | Đôi khi quá phức tạp cho ứng dụng nhỏ |
| Anemic Domain Model | Business logic dễ bị leak sang Service layer |

## 11.6 Câu hỏi ôn tập

1. Tại sao không nên cho Presentation layer gọi trực tiếp Data Access layer?
2. Business Layer nên xử lý những gì? Không nên xử lý gì?
3. So sánh Layered Architecture với Clean Architecture?
4. Làm thế nào để tránh Anemic Domain Model trong Layered Architecture?

---
**Tiếp theo**: [Chương 12: Clean Architecture](./02-clean-architecture.md)
