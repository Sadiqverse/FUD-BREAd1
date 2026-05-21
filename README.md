src/
│
├── app/
│   ├── router.tsx
│   ├── App.tsx
│   └── providers.tsx
│
├── firebase/
│   ├── config.ts
│   ├── auth.ts
│   └── firestore.ts
│
├── context/
│   ├── AuthContext.tsx
│   ├── ThemeContext.tsx
│   └── DataContext.tsx
│
├── services/
│   ├── auth.service.ts
│   ├── bread.service.ts
│   ├── production.service.ts
│   ├── sales.service.ts
│   └── reports.service.ts
│
├── layouts/
│   ├── DashboardLayout.tsx
│   ├── Sidebar.tsx
│   └── Navbar.tsx
│
├── components/
│   ├── common/
│   │   ├── ProtectedRoute.tsx
│   │   ├── PageHeader.tsx
│   │   └── SectionTitle.tsx
│   │
│   ├── dashboard/
│   │   ├── SalesChart.tsx
│   │   ├── LowStockAlert.tsx
│   │   ├── RecentActivity.tsx
│   │   └── RevenueCard.tsx
│   │
│   ├── forms/
│   │   ├── BreadForm.tsx
│   │   ├── ProductionForm.tsx
│   │   └── SalesForm.tsx
│   │
│   ├── tables/
│   │   ├── BreadTable.tsx
│   │   ├── ProductionTable.tsx
│   │   └── SalesTable.tsx
│   │
│   └── ui/
│       ├── Button.tsx
│       ├── Card.tsx
│       ├── Modal.tsx
│       ├── ConfirmDialog.tsx
│       ├── EmptyState.tsx
│       ├── Pagination.tsx
│       ├── SearchBar.tsx
│       ├── Spinner.tsx
│       ├── StatCard.tsx
│       ├── Input.tsx
│       ├── Select.tsx
│       ├── Badge.tsx
│       └── Table.tsx
│
├── pages/
│   ├── auth/
│   │   └── LoginPage.tsx
│   │
│   ├── dashboard/
│   │   └── DashboardPage.tsx
│   │
│   ├── bread/
│   │   └── BreadPage.tsx
│   │
│   ├── production/
│   │   └── ProductionPage.tsx
│   │
│   ├── sales/
│   │   └── SalesPage.tsx
│   │
│   ├── reports/
│   │   └── ReportsPage.tsx
│   │
│   └── NotFoundPage.tsx
│
├── hooks/
│   ├── useAuth.ts
│   ├── useTheme.ts
│   ├── useBread.ts
│   ├── useProduction.ts
│   └── useSales.ts
│
├── utils/
│   ├── types.ts
│   ├── constants.ts
│   ├── helpers.ts
│   ├── validators.ts
│   └── calculations.ts
│
├── styles/
│   └── globals.css
│
└── main.tsx
