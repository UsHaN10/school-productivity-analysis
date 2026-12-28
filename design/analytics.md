analytics/
├── controller/
│ ├── StudentAnalyticsController.java
│ ├── TeacherAnalyticsController.java
│ └── SchoolAnalyticsController.java
├── service/
│ ├── StudentAnalyticsService.java
│ ├── TeacherAnalyticsService.java
│ ├── AttendanceAnalyticsService.java
│ └── SchoolAnalyticsService.java
├── repository/
├── dto/
└── calculation/

Api endpoint design

GET /api/v1/analytics/students/{studentId}/overview?termId=12
GET /api/v1/analytics/students/{studentId}/subjects?academicYearId=4
GET /api/v1/analytics/classes/{classId}/performance?termId=12
GET /api/v1/analytics/teachers/me/overview?academicYearId=4
GET /api/v1/analytics/school/overview?academicYearId=4
GET /api/v1/analytics/school/grade-comparison?termId=12
