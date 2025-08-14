# Django DRF Cookbook 👨‍🍳

> A beginner-friendly recipe book for building production-ready APIs with Django REST Framework

Welcome to the Django DRF Cookbook! This guide is designed for developers who are new to Django REST Framework and want to learn best practices through practical, step-by-step recipes.

## 🍽️ What's on the Menu?

Each recipe in this cookbook provides:
- **Clear explanations** of what you're building and why
- **Complete code examples** you can copy and paste
- **Step-by-step instructions** that beginners can follow
- **Production-ready practices** that scale

## 📚 The Recipes

### 🚀 Getting Started

- **[Recipe 1: Getting Started](01-getting-started.md)** - Bootstrap your first DRF project with environment-based settings, authentication, and your first working API endpoint
- **[Recipe 2: Project Structure](02-project-structure.md)** - Organise code by business domain using services, selectors, and the three-layer architecture that scales from small teams to enterprises

### 🏗️ Core API Patterns

- **[Recipe 3: API Responses](03-api-responses.md)** - Build consistent response envelopes with proper error handling, pagination metadata, and request tracking that clients love
- **[Recipe 4: Serializers](04-serializers.md)** - Master data validation with purpose-built serializers for input, output, and updates, plus advanced validation patterns
- **[Recipe 5: Views and Services](05-views-and-services.md)** - Keep views thin and focused on HTTP while moving business logic to testable, reusable service layers

### 🎯 Design & Architecture

- **[Recipe 6: Contract-First Development](06-contract-first-development.md)** - Design OpenAPI contracts first, mock with Prism, enable parallel development, and validate implementation with Schemathesis

### ⚡ Performance & Database

- **[Recipe 7: Database Queries & Performance](07-database-queries.md)** - Eliminate N+1 queries, optimise with select_related/prefetch_related, and build efficient selectors that scale to millions of records

### 🧪 Quality & Testing

- **[Recipe 8: Testing Your APIs](08-testing.md)** - Write meaningful tests for endpoints, services, and serializers using factories, mocks, and contract validation

### 🔄 API Evolution & Versioning

- **[Recipe 9: API Versioning](09-api-versioning.md)** - Evolve APIs gracefully with URL-based versioning, deprecation strategies, and seamless client migrations

### 🛡️ Security & Production

- **[Recipe 10: Authentication & Security](10-authentication-security.md)** - *Coming soon* - Implement JWT authentication, permissions, rate limiting, and security best practices
- **[Recipe 11: Deployment Checklist](11-deployment-checklist.md)** - Ship to production confidently with Docker, environment configs, health checks, and monitoring setup

## 🎯 Who Is This For?

This cookbook is perfect if you:
- Are new to Django REST Framework
- Want to learn production-ready practices from the start
- Prefer learning through practical examples
- Need a reference guide for common patterns

## 🚀 Quick Start

New to DRF? Start with [Recipe 1: Getting Started](01-getting-started.md) and work through the recipes in order.

Already have some DRF experience? Jump to any recipe that interests you - they're designed to be standalone.

## 💡 Philosophy

This cookbook follows these core principles:

### 🎯 Contract-First Development
**Design your API contract first, then build code that perfectly matches it.**

Traditional development builds APIs backwards - code first, documentation later. This leads to inconsistent APIs, poor client experiences, and integration delays.

**Our approach:**
1. **Design the contract** - Write OpenAPI specifications before any code
2. **Mock immediately** - Use Prism to create working mock APIs
3. **Parallel development** - Frontend and backend teams work simultaneously
4. **Validate continuously** - Use Schemathesis to ensure implementation matches contract
5. **Evolve carefully** - Track breaking vs non-breaking changes

**Benefits:**
- 🎯 Clear requirements from day one
- 🚀 Frontend and backend teams work in parallel  
- 🔒 Prevents breaking changes through automation
- 📊 Self-documenting APIs that stay current
- 🤝 Happy clients who know exactly what to expect

**Tools we use:**
- **OpenAPI 3.0** for contract definition
- **Prism** for API mocking during development
- **Schemathesis** for automated contract testing
- **drf-spectacular** for contract-compliant Django views

### 🏗️ Separation of Concerns
- **Views**: Handle HTTP requests and responses
- **Serializers**: Validate input and format output  
- **Services**: Contain your business logic
- **Models**: Manage data persistence

### 🔒 Security by Default
Every recipe includes security considerations. Better to start secure than bolt it on later.

### 📊 Measure, Don't Guess
Performance matters. We'll show you how to identify and fix bottlenecks.

## 🤝 Contributing

Found a recipe that could be improved? Have a new recipe to share? Contributions are welcome!

## 📖 Advanced Reading

Once you've mastered these recipes, you might want to explore:
- API versioning strategies
- Advanced caching patterns
- Microservices with DRF
- GraphQL integration

---

Happy cooking! 👨‍🍳🚀