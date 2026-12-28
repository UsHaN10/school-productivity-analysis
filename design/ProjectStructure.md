backend/
├── src/main/java/com/schoolproductivity/
│ ├── SchoolProductivityApplication.java
│ ├── config/
│ ├── common/
│ │ ├── exception/
│ │ ├── response/
│ │ ├── pagination/
│ │ └── audit/
│ ├── security/
│ │ ├── SecurityConfig.java
│ │ ├── AuthenticationService.java
│ │ └── CurrentUserService.java
│ ├── identity/
│ ├── organization/
│ ├── students/
│ ├── staff/
│ ├── attendance/
│ ├── academics/
│ ├── allocation/
│ ├── assignments/
│ ├── workflows/
│ ├── communication/
│ ├── analytics/
│ └── reporting/
├── src/main/resources/
│ ├── application.yml
│ └── db/migration/
├── src/test/java/
├── Dockerfile
├── pom.xml
└── README.md

frontend/
├── src/
│ ├── app/
│ │ ├── router/
│ │ ├── providers/
│ │ └── layouts/
│ ├── components/
│ │ ├── ui/
│ │ ├── charts/
│ │ └── data-table/
│ ├── features/
│ │ ├── auth/
│ │ ├── students/
│ │ ├── staff/
│ │ ├── attendance/
│ │ ├── academics/
│ │ ├── assignments/
│ │ ├── workflows/
│ │ ├── notices/
│ │ └── analytics/
│ ├── pages/
│ ├── hooks/
│ ├── lib/
│ │ ├── api-client.ts
│ │ └── formatters.ts
│ ├── types/
│ └── main.tsx
├── public/
├── tests/
├── vite.config.ts
├── package.json
└── README.md

Role permissions

Capability | Student Teacher Management Principal System Admin
View own profile | Yes Yes Yes Yes Own profile only
View academic results | Own Assigned students As authorized School-wide No
Manage student results | No Assigned classes No by default Oversight/approval No
Record attendance | No Assigned classes Authorized staff tasks Oversight No
Manage class allocations | No Request/confirm Create and manage plans Approve/decline No
Manage accounts | No No No No by default Yes
Manage notices | View View/report Create/manage Create/manage No academic access
Handle complaints | Submit Submit/review assigned Submit/review assigned Review school issues System complaints
View analytics | Own Assigned students/classes Operational reports School-wide Technical monitoring only
