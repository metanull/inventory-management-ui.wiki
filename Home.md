# Welcome to the inventory-management-ui wiki!

[![CI/CD Pipeline](https://github.com/metanull/inventory-management-ui/actions/workflows/ci.yml/badge.svg)](https://github.com/metanull/inventory-management-ui/actions/workflows/ci.yml)
[![CodeQL](https://github.com/metanull/inventory-management-ui/actions/workflows/codeql.yml/badge.svg)](https://github.com/metanull/inventory-management-ui/actions/workflows/codeql.yml)
[![Dependabot Updates](https://github.com/metanull/inventory-management-ui/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/metanull/inventory-management-ui/actions/workflows/dependabot/dependabot-updates)
[![Generate Commit Documentation](https://github.com/metanull/inventory-management-ui/actions/workflows/generate-commit-docs.yml/badge.svg)](https://github.com/metanull/inventory-management-ui/actions/workflows/generate-commit-docs.yml)

## References:

Read more on our github pages:

- **Client**: [http://metanull.github.io/inventory-management-ui](http://metanull.github.io/inventory-management-ui)
- **API backend**: [http://metanull.github.io/inventory-app](http://metanull.github.io/inventory-app)


# Application Architecture

## Overview

A Vue.js 3 + TypeScript application for managing inventories of items, specifically designed for museums and cultural institutions. The application provides comprehensive CRUD operations for reference data (contexts, countries, languages, projects), and museum data (items, collections, images).

## Technology Stack

- **Frontend**: Vue.js 3.5.14 with Composition API (`<script setup>`)
- **Build Tool**: Vite
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS 
- **Icons**: Heroicons v2
- **State Management**: Pinia 3.0.3
- **Routing**: Vue Router 4.5.0
- **HTTP Client**: Axios 1.7.9
- **API Client**: @metanull/inventory-app-api-client v1.1.19-dev.715.1753
- **Testing**: Vitest with comprehensive unit and integration tests
- **Code Quality**: ESLint, Prettier, Husky pre-commit hooks

## Application Structure

```
src/
├── components/           # Reusable UI components
│   ├── format/          # Data formatting components
│   ├── global/          # Global overlay components  
│   ├── icons/           # Resource-specific icons
│   └── layout/          # Layout and structural components
├── composables/         # Vue composition functions
├── router/              # Vue Router configuration
├── stores/              # Pinia state management stores
├── types/               # TypeScript type definitions
├── utils/               # Utility functions
└── views/               # Page components
```

## Authentication System

### Implementation
- **Storage**: Local Storage (`auth_token` key)
- **API Integration**: Uses `MobileAppAuthenticationApi` from the client library
- **Protection**: Route guards prevent unauthorized access
- **State Management**: Centralized in `auth.ts` Pinia store

### Features
- Token-based authentication with automatic localStorage persistence
- Route-level protection with redirect to `/login`
- Automatic token attachment to API requests
- Logout functionality with token cleanup

## Application Template & Layout

### App.vue Structure
```vue
<template>
  <div id="app" class="min-h-screen bg-gray-50">
    <AppHeader />           <!-- Navigation and user menu -->
    <ErrorDisplay />        <!-- Global error notifications -->
    <main>
      <RouterView />        <!-- Page content -->
    </main>
    <AppFooter />           <!-- Application footer -->
    <LoadingOverlay />      <!-- Global loading spinner -->
    <DeleteConfirmation />  <!-- Delete confirmation modals -->
    <CancelChangesConfirmation /> <!-- Unsaved changes protection -->
  </div>
</template>
```

### Header Features
- Responsive navigation menu
- User authentication status display
- Resource navigation dropdown
- Mobile-friendly collapsible menu

### Footer
- Basic application information
- Consistent styling across all pages

## Navigation System

### Main Navigation
- **Home/Dashboard**: Application overview and quick access
- **Inventory**: 
  - 🛠️ _(under development)_
- **Reference Data**:
  - Projects: Museum and cultural institutions' projects
  - Contexts: Project categorization contexts
  - Countries: Geographic reference data
  - Languages: Multi-language support

### Routing Configuration
- Protected routes requiring authentication
- RESTful URL patterns (`/resources/:id`)
- Support for create operations (`/projects/new`)
- Automatic redirection for unauthenticated users

## Global Components

### Error Display (`ErrorDisplay.vue`)
- Centralized error notification system
- Pinia store integration (`errorDisplay.ts`)
- Dismissible error messages
- Consistent error formatting

### Loading Overlay (`LoadingOverlay.vue`)
- Full-screen loading indicator
- Pinia store integration (`loadingOverlay.ts`)
- Non-blocking overlay design
- Spinner animation

### Confirmation Modals
- **DeleteConfirmation**: Resource deletion confirmation
- **CancelChangesConfirmation**: Unsaved changes protection
- Modal overlay with backdrop click handling
- Keyboard navigation support

## Reference Data Resources (Projects, Contexts, Countries, Languages)

All reference data resources now use **consistent ListView/DetailView architecture** with standardized patterns across the application.

### Unified Features (Implemented Across All Resources)
1. **Consistent UI**: ListView component with responsive table → card layouts
2. **Advanced Functionality**: Search, filtering, sorting with smart caching
3. **Mobile Support**: Responsive design optimized for all screen sizes
4. **Inline Editing**: Three-mode DetailView system (view/edit/create)
5. **Loading States**: Smart loading with background refresh and descriptive messages
6. **Error Handling**: Centralized error management with user-friendly messages
7. **State Management**: Advanced Pinia stores with reactive updates

## API Integration & Client Library

### API Client Configuration
```typescript
// Base configuration pattern used across all stores
const createApiClient = () => {
  const baseURL = import.meta.env.VITE_API_BASE_URL || 'http://127.0.0.1:8000/api'
  const configuration = new Configuration({
    basePath: baseURL,
    accessToken: authStore.token
  })
  return new ResourceApi(configuration)
}
```

## Component Architecture

### Layout Components

#### ListView Component
**Purpose**: Standardized list view layout for resource collections
**Features**:
- Responsive design (table → cards on mobile)
- Integrated search functionality
- Filter button integration
- Empty state handling
- Loading state management
- Action button placement
- Add button integration

#### DetailView Component  
**Purpose**: Standardized detail view for individual resources
**Features**:
- Three-mode system (view/edit/create)
- Status card integration
- Unsaved changes detection
- Form validation integration
- Responsive layout
- Navigation integration
- Action button management

### Format Components
- `DisplayText`: Consistent text display with formatting
- `FormInput`: Standardized form inputs with validation
- `DescriptionList`: Key-value pair display layout
- `DateDisplay`: Consistent date formatting
- `UuidDisplay`: UUID formatting with copy functionality
- `Toggle`: Status toggle switches with variants

### Global Components
- `StatusCard`: Resource status indicators
- `SearchControl`: Debounced search input
- `FilterButton`: Resource filtering controls
- Action buttons (View/Edit/Delete/Save/Cancel)

## State Management (Pinia Stores)

### Store Pattern
All stores follow consistent patterns:
- Reactive state with `ref()`
- Computed properties for derived state
- Async actions with error handling
- Loading state management
- Centralized API client configuration

### Store Implementations

#### Auth Store (`auth.ts`)
- Token management with localStorage persistence
- Authentication state tracking
- API client configuration
- Login/logout functionality

### Global Feature Stores
- `errorDisplay.ts`: Centralized error notification management
- `loadingOverlay.ts`: Global loading state management
- `deleteConfirmation.ts`: Delete confirmation modal state
- `cancelChangesConfirmation.ts`: Unsaved changes protection

## Future Development Priorities

### Next Phase: Core Inventory Features
1. **Items**: Primary inventory management with metadata and media
2. **Partners**: Institution relationship management
3. **Collections**: Grouping and organization features
4. **Tags**: Advanced metadata and categorization

### Long-Term Enhancements
1. **Accessibility**: ARIA labels and enhanced keyboard navigation
2. **Internationalization**: Multi-language support integration
3. **Advanced Search**: Cross-resource search capabilities
4. **Bulk Operations**: Multi-select actions across all resources

