# Architecture Documentation

## System Overview

The Hospital Resource Utilization & Patient Outcomes Dashboard is a React-based single-page application (SPA) designed to provide real-time analytics for hospital operations teams.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRESENTATION LAYER                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Sidebar   │  │   Header    │  │  Main Content│             │
│  │  (Navigation)│  │(Search/Notif)│  │  (Dashboard) │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    COMPONENT LAYER                       │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │    │
│  │  │   KPI    │ │  Charts  │ │  Filters │ │  Tables  │   │    │
│  │  │  Cards   │ │          │ │          │ │          │   │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐                │    │
│  │  │  Alerts  │ │Bottlenecks│ │  Export  │                │    │
│  │  │          │ │          │ │          │                │    │
│  │  └──────────┘ └──────────┘ └──────────┘                │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DATA/STATE LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Mock Data  │  │   Filters   │  │   State     │             │
│  │  (500+ rec) │  │   Context   │  │  Management │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      UTILITY LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Date Utils │  │  Formatters │  │   Helpers   │             │
│  │  (date-fns) │  │             │  │             │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

## Component Hierarchy

```
App
├── Sidebar (Navigation)
├── Header (Search, Notifications, User Profile)
└── Main Content (Router)
    ├── Dashboard
    │   ├── FilterPanel
    │   ├── KPISummary
    │   │   └── KPICard (x8)
    │   ├── TrendChart
    │   ├── DepartmentComparisonChart
    │   ├── PeakHoursHeatmap
    │   ├── PatientOutcomes
    │   ├── ResourceAlerts
    │   ├── BottleneckFlags
    │   └── AdmissionsTable
    ├── Analytics
    ├── Admissions
    ├── BedManagement
    ├── DoctorSchedule
    ├── Procedures
    ├── Reports
    ├── Alerts
    ├── Calendar
    └── Settings
```

## Data Flow

1. **User Interaction** → Filter change / Tab navigation
2. **State Update** → FilterContext updates
3. **Data Filtering** → Mock data filtered based on criteria
4. **Component Re-render** → Charts and tables update
5. **Visual Feedback** → Toast notifications

## Key Design Decisions

### 1. Component Composition
- Each chart is a self-contained component
- Reusable KPICard for all metrics
- Shared FilterPanel across pages

### 2. State Management
- React useState for local state
- Props drilling for component communication
- useMemo for expensive calculations

### 3. Data Handling
- Mock data in separate module
- Filtering functions for each data type
- TypeScript interfaces for type safety

### 4. Styling Approach
- Tailwind CSS for utility-first styling
- shadcn/ui for consistent component design
- CSS variables for theming

## Performance Optimizations

1. **useMemo** - Memoized filtered data calculations
2. **Lazy Loading** - Components loaded on demand
3. **Virtual Scrolling** - For large data tables (future)
4. **Debounced Search** - For search inputs

## Scalability Considerations

### Current (Frontend-only)
- 500 sample records
- Client-side filtering
- Static mock data

### Future (With Backend)
- PostgreSQL database
- FastAPI backend
- Server-side pagination
- Redis caching
- WebSocket real-time updates

## Security Considerations

1. **Input Validation** - All user inputs sanitized
2. **XSS Prevention** - React's built-in escaping
3. **CORS** - Configured for API calls (future)
4. **Authentication** - JWT tokens (future)

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px
- Large Desktop: > 1280px
