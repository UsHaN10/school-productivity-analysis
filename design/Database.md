```mermaid
erDiagram
    USER ||--o| STUDENT : identifies
    USER ||--o| TEACHER : identifies
    ROLE ||--o{ USER_ROLE : grants
    USER ||--o{ USER_ROLE : has

    ACADEMIC_YEAR ||--o{ TERM : contains
    ACADEMIC_YEAR ||--o{ CLASS_ENROLLMENT : governs
    STUDENT ||--o{ CLASS_ENROLLMENT : enrolls
    SCHOOL_CLASS ||--o{ CLASS_ENROLLMENT : includes

    SCHOOL_CLASS ||--o{ TEACHER_ASSIGNMENT : receives
    TEACHER ||--o{ TEACHER_ASSIGNMENT : teaches
    SUBJECT ||--o{ TEACHER_ASSIGNMENT : assigned

    STUDENT ||--o{ ATTENDANCE_RECORD : has
    STUDENT ||--o{ ASSESSMENT_RESULT : earns
    ASSESSMENT ||--o{ ASSESSMENT_RESULT : records
    SUBJECT ||--o{ ASSESSMENT : assesses
    TERM ||--o{ ASSESSMENT : groups

    TEACHER ||--o{ ASSIGNMENT : creates
    ASSIGNMENT ||--o{ SUBMISSION : receives
    STUDENT ||--o{ SUBMISSION : submits

    USER ||--o{ LEAVE_REQUEST : requests
    USER ||--o{ NOTIFICATION : receives
```

Core tables
Table Important fields
users id, username, email, password_hash, status
roles id, role_code, name
user_roles user_id, role_id
students id, user_id, admission_number, enrollment_date, leaving_date
teachers id, user_id, employee_number, employment dates
academic_years id, name, start_date, end_date, status
terms id, academic_year_id, term_number, dates
school_classes id, grade, section, academic_year_id
subjects id, subject_code, name
class_enrollments student_id, class_id, academic_year_id, dates
teacher_assignments teacher_id, class_id, subject_id, dates
attendance_records student_id, date, status, recorded_by
staff_attendance teacher_id, date, check_in, check_out, status
assessments subject_id, term_id, class_id, max_marks, weight
assessment_results assessment_id, student_id, marks, status
assignments teacher_id, title, deadline, status
submissions assignment_id, student_id, submitted_at, feedback
leave_requests requester_id, dates, reason, status
allocation_plans academic_year_id, status, created_by
allocation_plan_items plan_id, teacher_id, class_id, subject_id
notices title, content, audience, publish dates
complaints reporter_id, category, description, status
audit_logs actor_id, action, entity_type, entity_id, timestamp
