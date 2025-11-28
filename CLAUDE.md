# CLAUDE.md - AI Assistant Guide for ShoppingApp

## Project Overview

**ShoppingApp** is an e-commerce application repository. This document provides comprehensive guidance for AI assistants working on this codebase.

**Status**: New project - establishing structure and conventions

---

## Repository Information

- **Repository**: shoppingApp
- **Type**: E-commerce/Shopping Application
- **Current State**: Initial setup phase

---

## Recommended Project Structure

When developing this shopping application, follow this conventional structure:

```
shoppingApp/
├── src/                          # Source code
│   ├── api/                      # API layer
│   │   ├── routes/              # API route definitions
│   │   ├── controllers/         # Request handlers
│   │   └── middleware/          # Express middleware
│   ├── services/                # Business logic layer
│   │   ├── product.service.js   # Product operations
│   │   ├── cart.service.js      # Shopping cart logic
│   │   ├── order.service.js     # Order processing
│   │   ├── user.service.js      # User management
│   │   └── payment.service.js   # Payment processing
│   ├── models/                  # Data models/schemas
│   │   ├── Product.js
│   │   ├── User.js
│   │   ├── Order.js
│   │   └── Cart.js
│   ├── utils/                   # Utility functions
│   │   ├── validators.js        # Input validation
│   │   ├── formatters.js        # Data formatting
│   │   └── helpers.js           # General helpers
│   ├── config/                  # Configuration files
│   │   ├── database.js
│   │   └── environment.js
│   └── app.js                   # Application entry point
├── tests/                       # Test files
│   ├── unit/                    # Unit tests
│   ├── integration/             # Integration tests
│   └── e2e/                     # End-to-end tests
├── docs/                        # Documentation
│   ├── API.md                   # API documentation
│   ├── ARCHITECTURE.md          # Architecture decisions
│   └── SETUP.md                 # Setup instructions
├── scripts/                     # Build/deployment scripts
├── .env.example                 # Environment variables template
├── .gitignore                   # Git ignore rules
├── package.json                 # Node.js dependencies
└── README.md                    # Project overview
```

---

## Core Components

### 1. Product Management
- Product catalog with categories and filtering
- Product search functionality
- Inventory tracking
- Product variants (size, color, etc.)

### 2. Shopping Cart
- Add/remove items
- Update quantities
- Price calculations
- Session/persistent cart storage

### 3. User Management
- Authentication (register/login)
- User profiles
- Address management
- Order history

### 4. Order Processing
- Checkout flow
- Order creation and tracking
- Order status updates
- Email notifications

### 5. Payment Integration
- Payment gateway integration
- Transaction handling
- Payment verification
- Refund processing

---

## Development Workflows

### Branch Strategy

- **Main branch**: `main` or `master` - production-ready code
- **Development branch**: `develop` - integration branch
- **Feature branches**: `feature/feature-name` - new features
- **Bug fix branches**: `fix/bug-description` - bug fixes
- **Hotfix branches**: `hotfix/critical-fix` - urgent production fixes
- **Claude branches**: `claude/*` - AI assistant working branches

### Commit Conventions

Use conventional commit messages:

```
feat: add product search functionality
fix: correct cart total calculation
docs: update API documentation
test: add unit tests for order service
refactor: simplify payment validation logic
chore: update dependencies
```

### Testing Strategy

1. **Unit Tests**: Test individual functions and methods
2. **Integration Tests**: Test component interactions
3. **E2E Tests**: Test complete user workflows
4. **Coverage Target**: Aim for 80%+ code coverage

### Code Review Checklist

- [ ] Code follows project conventions
- [ ] Tests are included and passing
- [ ] No security vulnerabilities introduced
- [ ] Error handling is appropriate
- [ ] Documentation is updated
- [ ] No console.logs in production code

---

## Coding Conventions

### JavaScript/TypeScript Style

```javascript
// Use camelCase for variables and functions
const productPrice = 99.99;
function calculateTotal(items) { ... }

// Use PascalCase for classes and constructors
class ProductService { ... }

// Use UPPER_CASE for constants
const MAX_CART_ITEMS = 100;
const API_TIMEOUT = 5000;

// Prefer const over let, avoid var
const userId = req.user.id;
let itemCount = 0;

// Use async/await over callbacks
async function fetchProducts() {
  const products = await Product.find();
  return products;
}
```

### Error Handling

```javascript
// Always handle errors explicitly
try {
  const result = await processPayment(order);
  return result;
} catch (error) {
  logger.error('Payment processing failed:', error);
  throw new PaymentError('Failed to process payment', error);
}

// Use custom error classes
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}
```

### API Response Format

```javascript
// Success response
{
  "success": true,
  "data": { ... },
  "message": "Operation successful"
}

// Error response
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid product ID",
    "field": "productId"
  }
}
```

---

## Security Best Practices

### Input Validation

```javascript
// Always validate and sanitize user input
const validateProduct = (product) => {
  if (!product.name || product.name.length < 3) {
    throw new ValidationError('Product name must be at least 3 characters');
  }
  if (typeof product.price !== 'number' || product.price < 0) {
    throw new ValidationError('Invalid product price');
  }
  // Sanitize HTML to prevent XSS
  product.description = sanitizeHtml(product.description);
  return product;
};
```

### Authentication & Authorization

- Use JWT tokens for authentication
- Implement role-based access control (RBAC)
- Hash passwords with bcrypt (minimum 10 rounds)
- Validate tokens on every protected route
- Implement rate limiting on auth endpoints

### Data Protection

- Never commit secrets to version control
- Use environment variables for sensitive data
- Encrypt sensitive user data at rest
- Use HTTPS for all communications
- Implement CSRF protection

### SQL Injection Prevention

```javascript
// Use parameterized queries
// BAD
const query = `SELECT * FROM products WHERE id = ${productId}`;

// GOOD
const query = 'SELECT * FROM products WHERE id = ?';
const result = await db.query(query, [productId]);
```

---

## Database Schema Guidelines

### Product Schema
```javascript
{
  id: UUID,
  name: String (required, indexed),
  description: Text,
  price: Decimal (required, min: 0),
  category: String (indexed),
  sku: String (unique),
  inventory: {
    quantity: Integer (default: 0),
    reserved: Integer (default: 0)
  },
  images: [String],
  variants: [Object],
  isActive: Boolean (default: true),
  createdAt: DateTime,
  updatedAt: DateTime
}
```

### Order Schema
```javascript
{
  id: UUID,
  userId: UUID (foreign key),
  items: [{
    productId: UUID,
    quantity: Integer,
    price: Decimal,
    variant: Object
  }],
  status: Enum ['pending', 'processing', 'shipped', 'delivered', 'cancelled'],
  paymentStatus: Enum ['pending', 'paid', 'failed', 'refunded'],
  totalAmount: Decimal,
  shippingAddress: Object,
  billingAddress: Object,
  createdAt: DateTime,
  updatedAt: DateTime
}
```

---

## API Design Principles

### RESTful Conventions

```
GET    /api/products           # List all products
GET    /api/products/:id       # Get single product
POST   /api/products           # Create product
PUT    /api/products/:id       # Update product
DELETE /api/products/:id       # Delete product

GET    /api/cart               # Get user's cart
POST   /api/cart/items         # Add item to cart
PUT    /api/cart/items/:id     # Update cart item
DELETE /api/cart/items/:id     # Remove cart item

POST   /api/orders             # Create order
GET    /api/orders/:id         # Get order details
GET    /api/users/:id/orders   # Get user's orders
```

### Pagination

```javascript
// Request
GET /api/products?page=1&limit=20&sort=-createdAt

// Response
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Filtering and Search

```javascript
// Filter by category and price range
GET /api/products?category=electronics&minPrice=100&maxPrice=500

// Search by name
GET /api/products?search=laptop

// Combine filters
GET /api/products?category=electronics&search=laptop&sort=-price
```

---

## Performance Optimization

### Caching Strategy

- Cache product catalog (Redis/Memcached)
- Cache user sessions
- Implement ETags for API responses
- Use CDN for static assets

### Database Optimization

- Index frequently queried fields
- Use database connection pooling
- Implement query result caching
- Optimize N+1 queries with eager loading

### Code Optimization

```javascript
// Use bulk operations instead of loops
// BAD
for (const item of items) {
  await Product.update(item.id, item);
}

// GOOD
await Product.bulkUpdate(items);

// Implement lazy loading for large datasets
// Load product details only when needed
```

---

## Testing Guidelines

### Unit Test Example

```javascript
describe('CartService', () => {
  describe('addItem', () => {
    it('should add item to empty cart', async () => {
      const cart = new Cart();
      const item = { productId: '123', quantity: 2 };

      await cart.addItem(item);

      expect(cart.items).toHaveLength(1);
      expect(cart.items[0].quantity).toBe(2);
    });

    it('should increase quantity if item already exists', async () => {
      const cart = new Cart();
      const item = { productId: '123', quantity: 2 };

      await cart.addItem(item);
      await cart.addItem(item);

      expect(cart.items).toHaveLength(1);
      expect(cart.items[0].quantity).toBe(4);
    });
  });
});
```

### Integration Test Example

```javascript
describe('Product API', () => {
  it('should create a new product', async () => {
    const productData = {
      name: 'Test Product',
      price: 29.99,
      category: 'electronics'
    };

    const response = await request(app)
      .post('/api/products')
      .send(productData)
      .expect(201);

    expect(response.body.success).toBe(true);
    expect(response.body.data.name).toBe('Test Product');
  });
});
```

---

## AI Assistant Guidelines

### When Working on This Project

1. **Always Read Before Modifying**: Never propose changes to code you haven't read
2. **Follow Conventions**: Adhere to the coding style and patterns established
3. **Security First**: Check for vulnerabilities (SQL injection, XSS, authentication issues)
4. **Test Coverage**: Include tests with new features
5. **Documentation**: Update relevant docs when making changes
6. **Keep It Simple**: Avoid over-engineering; implement what's requested

### Common E-commerce Pitfalls to Avoid

1. **Race Conditions**: Handle concurrent cart updates and inventory management
2. **Price Manipulation**: Always validate prices server-side
3. **Inventory Overselling**: Implement proper stock reservation
4. **Decimal Precision**: Use proper decimal types for monetary values
5. **Session Security**: Protect against session hijacking
6. **Payment Security**: Never store full credit card numbers
7. **Order Integrity**: Ensure atomic order creation (all or nothing)

### Questions to Ask Before Implementation

- [ ] What's the expected user flow?
- [ ] What are the edge cases?
- [ ] How should errors be handled?
- [ ] What data needs to be validated?
- [ ] Are there performance implications?
- [ ] What are the security considerations?
- [ ] Does this need to be backward compatible?

### Commit and Push Process

1. Make changes in logical, atomic commits
2. Write clear commit messages following conventions
3. Ensure tests pass before committing
4. Push to the designated claude/* branch
5. Create descriptive pull request with summary

---

## Environment Variables

```bash
# Application
NODE_ENV=development
PORT=3000
API_VERSION=v1

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=shopping_app
DB_USER=dbuser
DB_PASSWORD=secret

# Authentication
JWT_SECRET=your-secret-key
JWT_EXPIRY=24h
SESSION_SECRET=your-session-secret

# Payment Gateway
STRIPE_API_KEY=sk_test_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx

# Email Service
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=noreply@shoppingapp.com
EMAIL_PASSWORD=secret

# Redis Cache
REDIS_HOST=localhost
REDIS_PORT=6379

# File Storage
STORAGE_TYPE=local # or 's3'
AWS_S3_BUCKET=shopping-app-images
AWS_ACCESS_KEY_ID=xxxxx
AWS_SECRET_ACCESS_KEY=xxxxx
```

---

## Common Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test
npm run test:watch
npm run test:coverage

# Linting
npm run lint
npm run lint:fix

# Build for production
npm run build

# Start production server
npm start

# Database migrations
npm run migrate
npm run migrate:rollback

# Seed database
npm run seed
```

---

## Useful Resources

### Documentation
- API documentation: `/docs/API.md`
- Architecture decisions: `/docs/ARCHITECTURE.md`
- Setup guide: `/docs/SETUP.md`

### External Resources
- Express.js: https://expressjs.com/
- MongoDB/Mongoose: https://mongoosejs.com/
- PostgreSQL: https://www.postgresql.org/docs/
- Stripe API: https://stripe.com/docs/api
- Jest Testing: https://jestjs.io/docs/getting-started

---

## Troubleshooting

### Common Issues

**Port Already in Use**
```bash
# Find process using port 3000
lsof -i :3000
# Kill the process
kill -9 <PID>
```

**Database Connection Issues**
- Check database is running
- Verify connection credentials
- Ensure database exists
- Check firewall rules

**Test Failures**
- Clear test database between runs
- Check for timing issues in async tests
- Verify mock data is correct
- Run tests individually to isolate issues

---

## Version History

- **v1.0.0** (2025-11-28): Initial CLAUDE.md creation - project setup phase

---

## Contributing

When contributing to this project:

1. Create a feature branch from `develop`
2. Make your changes following these conventions
3. Add/update tests as needed
4. Update documentation
5. Submit a pull request with clear description
6. Ensure CI/CD pipeline passes

---

## Contact & Support

For questions about this codebase:
- Check existing documentation in `/docs`
- Review this CLAUDE.md file
- Examine test files for usage examples
- Look at similar implementations in the codebase

---

**Last Updated**: 2025-11-28
**Maintained By**: AI Assistant / Development Team
