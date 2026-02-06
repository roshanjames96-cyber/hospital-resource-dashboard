# 🏥 Hospital Resource Utilization & Patient Outcomes Dashboard

[![React](https://img.shields.io/badge/React-18.0+-61DAFB?logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4+-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-5.0+-646CFF?logo=vite)](https://vitejs.dev/)

> **GUVI Hackathon Submission** - Interactive analytics dashboard for hospital operations teams to monitor, analyze, and optimize resource utilization across departments in a multi-specialty hospital network.

---

## 🚀 Live Demo

**Deployed Application:** [https://r24i2i5wnlqkw.ok.kimi.link](https://r24i2i5wnlqkw.ok.kimi.link)

---

## 📋 Problem Statement

Design and build an interactive analytics dashboard for hospital operations teams to:
- Monitor patient admissions, bed occupancy, doctor workloads
- Track procedure volumes, emergency cases, discharge turnaround times
- Analyze patient outcomes across departments
- Identify operational bottlenecks and predict resource needs
- Support both short-term staffing decisions and long-term capacity planning

---

## ✨ Features Implemented

### 📊 Core KPIs (All 9 Required Metrics)

| KPI | Value | Trend |
|-----|-------|-------|
| Average Length of Stay (ALOS) | 4.2 days | ↓ -2.3% |
| Bed Occupancy Rate | 78.5% | ↑ +5.2% |
| Total Admissions | 1,338 | ↑ +12.5% |
| Readmission Rate (30-day) | 8.5% | ↓ -1.2% |
| Procedure Volume | 1,847 | ↑ +8.7% |
| Doctor Utilization | 82.3% | ↑ +3.5% |
| Avg Cost Per Patient | ₹87.5K | ↓ -4.2% |
| Total Revenue | ₹12.45Cr | ↑ +15.8% |
| Patient Outcomes | 90% Positive | ↑ +2.5% |

### 📈 Interactive Visualizations

1. **Trend Analysis Chart** - Multi-metric time series (Admissions, Occupancy, Revenue, Procedures)
2. **Department Comparison** - Horizontal bar charts for cross-department analysis
3. **Peak Hours Heatmap** - 24x7 admission pattern visualization for staffing optimization
4. **Patient Outcomes** - Interactive pie chart with distribution and trend views

### 🔍 Advanced Filtering

- **Date Range:** 7/30/90 days or custom date picker
- **Branch Filter:** 5 hospital branches (Mumbai, Delhi, Bangalore, Chennai, Hyderabad)
- **Department Filter:** 6 departments (Cardiology, Oncology, Orthopedics, Pediatrics, Emergency, General Medicine)
- **Admission Type:** Emergency / Scheduled
- **Insurance Type:** Private / Government / Self-Pay / Corporate

### 🚨 Alerts & Bottlenecks

- **Resource Alerts:** Critical/Warning/Info with real-time notifications
- **Bottleneck Identification:** Root cause analysis with affected patient counts
- **Dismissible Alerts:** Toast notifications for user actions

### 📋 Data Management

- **Admissions Table:** Paginated table with search and filter
- **500+ Sample Records:** Realistic mock data for demonstration
- **Export Functionality:** PDF/CSV/Excel report generation

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Frontend Framework** | React 18+ with TypeScript |
| **Build Tool** | Vite 7+ |
| **Styling** | Tailwind CSS 3.4 |
| **UI Components** | shadcn/ui (40+ components) |
| **Charts** | Recharts |
| **Date Handling** | date-fns |
| **Notifications** | Sonner |
| **Icons** | Lucide React |

---

## 📁 Project Structure

```
├── src/
│   ├── components/
│   │   ├── alerts/           # ResourceAlerts, BottleneckFlags
│   │   ├── charts/           # TrendChart, DepartmentComparison, PeakHoursHeatmap, PatientOutcomes
│   │   ├── dashboard/        # Main Dashboard component
│   │   ├── filters/          # FilterPanel with date/branch/department filters
│   │   ├── kpi/              # KPICard, KPISummary
│   │   ├── layout/           # Sidebar, Header
│   │   └── tables/           # AdmissionsTable with pagination
│   ├── data/
│   │   └── mockData.ts       # 500+ sample records
│   ├── types/
│   │   └── index.ts          # TypeScript interfaces
│   ├── lib/
│   │   └── utils.ts          # Utility functions
│   ├── components/ui/        # shadcn/ui components
│   ├── App.tsx               # Main application
│   └── main.tsx              # Entry point
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <your-github-repo-url>

# Navigate to project directory
cd hospital-dashboard

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

### Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Production Build

```bash
npm run build
```

The built files will be in the `dist/` directory.

---

## 📊 Dashboard Pages

| Page | Description |
|------|-------------|
| **Dashboard** | Main overview with all KPIs, charts, alerts, and admissions table |
| **Analytics** | Detailed charts and reports for deep analysis |
| **Admissions** | Patient admission management with search and filter |
| **Bed Management** | Real-time bed occupancy across departments |
| **Doctor Schedule** | Staff utilization tracking and top performers |
| **Procedures** | Procedure volume tracking and success rates |
| **Reports** | PDF/Excel/CSV export options |
| **Alerts** | All notifications and bottlenecks in one place |
| **Calendar** | Schedule view for appointments |
| **Settings** | Configuration options |

---

## 🎯 Key Features for Hackathon Evaluation

### ✅ Functional Requirements Met

1. **Patient Admissions Tracking** - Real-time admission/discharge counts with trends
2. **Bed Occupancy Monitoring** - Visual progress bars and percentage tracking
3. **Doctor Workload Management** - Utilization percentages and patient counts
4. **Procedure Volume Analytics** - Department-wise procedure tracking
5. **Emergency vs Scheduled Analysis** - Ratio breakdown with visual indicators
6. **Discharge Turnaround** - Average length of stay calculations
7. **Patient Outcomes** - 4-category classification (Recovered/Improved/Transferred/Deceased)
8. **Department Drill-down** - Filter by all 6 departments
9. **Time Period Analysis** - Daily/Weekly/Monthly/Quarterly trends
10. **Branch Comparison** - 5 hospital branches with comparative metrics

### ✅ Advanced Features

1. **Operational Bottleneck Detection** - Automated identification with root cause analysis
2. **Predictive Alerts** - Resource shortage warnings (ICU beds, ventilators)
3. **Monthly Performance Summaries** - Exportable reports
4. **Cost Analytics** - Cost per discharge and billing breakdown
5. **Readmission Rate Tracking** - 30-day readmission analysis
6. **Peak Hour Insights** - Heatmap for staffing optimization
7. **Interactive Filters** - Multi-dimensional filtering system
8. **Responsive Design** - Works on desktop, tablet, and mobile

---

## 🎨 UI/UX Highlights

- **Modern Dark Sidebar** - Collapsible navigation with 10 menu items
- **Color-coded KPI Cards** - Visual distinction with trend indicators
- **Interactive Charts** - Hover tooltips and clickable legends
- **Toast Notifications** - User feedback for all actions
- **Smooth Animations** - Fade-in effects and transitions
- **Professional Color Scheme** - Blue primary with semantic colors (green/red/amber)

---

## 📹 Demo Video

**Video Link:** [Your YouTube/Google Drive Link Here]

> Record a 2-3 minute screen recording showing:
> 1. Dashboard overview with KPIs
> 2. Interactive filters in action
> 3. Chart drill-downs
> 4. Alerts and bottlenecks
> 5. Admissions table with search

---

## 🧪 Sample Data

The dashboard includes realistic mock data:
- **500+ Patient Admissions** across 90 days
- **5 Hospital Branches** with 1,150 total beds
- **6 Departments** with varying capacities
- **12 Doctors** with utilization tracking
- **13 Procedures** with cost and duration

---

## 🔮 Future Enhancements

- [ ] Backend API integration (FastAPI/Node.js)
- [ ] PostgreSQL database for real data
- [ ] Authentication and role-based access
- [ ] Real-time WebSocket updates
- [ ] Machine learning for predictive analytics
- [ ] Mobile app (React Native)
- [ ] Multi-language support

---

## 👨‍💻 Team Information

**Hackathon:** GUVI x HCL Hackathon  
**Problem Statement:** Hospital Resource Utilization & Patient Outcomes Dashboard  
**Submission Date:** February 2025

---

## 📄 License

This project is created for hackathon submission purposes.

---

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) for beautiful UI components
- [Recharts](https://recharts.org/) for interactive charts
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling
- [Lucide](https://lucide.dev/) for beautiful icons

---

## 📞 Contact

For any queries regarding this project, please reach out via the hackathon platform.

---

**⭐ Star this repository if you found it helpful!**
