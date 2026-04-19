# Keycloak Bookshop Demo - Distributed Authentication System

A sophisticated demonstration of distributed application architecture with multiple microservices using Keycloak for authentication and authorization. This project showcases enterprise-level identity and access management across diverse application types.

## Project Overview

A multi-tier e-commerce platform demonstrating:
- **OAuth 2.0 Authorization Code Flow** with Keycloak
- **Microservices Architecture** with multiple independent services
- **Cross-service Authentication** with token propagation
- **Different Client Types** - Web apps and REST services
- **Role-Based Access Control (RBAC)** across services
- **Docker Deployment** with containerized services

## Problem Addressed

Traditional monolithic applications struggle with:
- Centralized authentication bottlenecks
- User session management across services
- Token propagation complexity
- Role-based authorization at scale

This project demonstrates modern solutions using industry-standard OAuth 2.0/OIDC protocols.

## Architecture Components

### Applications

1. **Shop (Quarkus)** - Frontend web application
   - OAuth 2.0 Authorization Code Flow client
   - Displays available products from PIM service
   - User-specific shopping experience
   - Uses Quarkus extensions for OAuth integration

2. **Checkout (React.JS)** - Frontend checkout interface
   - Keycloak JavaScript Adapter integration
   - Client-side OAuth token handling
   - Shopping cart review and purchase

3. **PIM Service (Quarkus)** - Product Information Management
   - BearerOnly token validation
   - Product catalog management
   - Only accessible with valid bearer token
   - REST API for product queries

4. **Cart Service (Quarkus)** - Shopping cart management
   - User-context operations
   - Token propagation from frontend
   - Cart persistence per user
   - Private service (indirect access only)

5. **Keycloak Server** - Identity & Access Management
   - User credential management
   - OAuth 2.0/OIDC provider
   - Token issuance and validation
   - Role and permission management

## Technical Stack

- **Frontend:** React.JS with Keycloak JavaScript Adapter, Quarkus Web App
- **Backend Services:** Quarkus (lightweight, cloud-native)
- **Authentication:** Keycloak (Open-source identity server)
- **Protocols:** OAuth 2.0, OpenID Connect (OIDC)
- **Deployment:** Docker, Docker Compose
- **API Communication:** REST with Bearer Tokens

## Security Patterns Implemented

- OAuth 2.0 Authorization Code Flow  
- Bearer token validation  
- Token propagation across services  
- Role-based access control (RBAC)  
- Client credentials verification  
- Secure token storage  
- Cross-origin resource sharing (CORS) configuration  

## What I Learned

- OAuth 2.0 and OpenID Connect protocols
- Keycloak deployment and configuration
- Microservices authentication patterns
- Token-based authorization
- Quarkus framework capabilities
- React integration with Keycloak
- Docker containerization for distributed systems
- Service-to-service communication with tokens
- Bearer token validation
- Role and policy management

## My Contributions

- Keycloak server configuration and setup
- Shop application implementation with OAuth flow
- Checkout application with React-Keycloak integration
- PIM service with token validation
- Cart service development
- Docker Compose configuration
- API security implementation
- Token propagation logic
- Authentication flow implementation

## Deployment & Runtime

```bash
# All services packaged in Docker image:
ghcr.io/dasniko/keycloak-bookshop-demo:0.0.11

# Service endpoints configured at:
- Keycloak: http://keycloak:8080
- Shop: http://shop:8080
- Checkout: http://checkout:3000
- PIM: http://pim:8080
- Cart: http://cart:8080
```

## Authentication Flow

```
User → Shop/Checkout
  ├─ Redirect to Keycloak login
  ├─ User authenticates
  └─ OAuth Code returned to app
  
App → Keycloak (backchannel)
  ├─ Exchange code for token
  └─ Get access token
  
App → PIM Service
  ├─ Include Bearer token
  └─ Retrieve authorized products
```

## Real-World Applications

- Multi-tenant SaaS platforms
- Microservices-based e-commerce
- API-first architectures
- Enterprise security implementations
- Cloud-native applications

## Key Insights

1. **Separation of Concerns:** Authentication handled centrally
2. **Scalability:** Services scale independently with shared auth
3. **Security:** Token-based, stateless authentication
4. **Standards Compliance:** OAuth 2.0/OIDC industry standards
5. **Developer Experience:** Simplified token management

