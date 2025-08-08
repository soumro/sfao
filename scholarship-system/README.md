# Scholarship Record Web App using Laravel

**1. Database Design**
We begin by designing appropriate tables to store student and scholarship information.

1.1 students Table

```sql
-   id (BIGINT, Primary Key)
-   university_id (STRING)
-   name (STRING)
-   father_name (STRING)
-   father_cnic (STRING)
-   program (STRING)
-   year_of_admission (YEAR or INT)
-   district (STRING)
-   gpa (DECIMAL)
-   annual_income (DECIMAL)
-   tuition_fee (DECIMAL)
-   created_at / updated_at (TIMESTAMPS)
```

    1.2 scholarships Table

```sql
-   id (BIGINT, Primary Key)
-   name (STRING)
-   organization (STRING)
-   year (YEAR)
-   created_at / updated_at (TIMESTAMPS)
```

    1.3 student_scholarship Table (Pivot Table)

```sql
-   id (BIGINT, Primary Key)
-   student_id (Foreign Key)
-   scholarship_id (Foreign Key)
-   cheque_number (STRING, Unique)
-   awarded_date (DATE)
-   amount_awarded (DECIMAL)
-   created_at / updated_at (TIMESTAMPS)
```

**2. Laravel Project Setup**

    -1. Create a Laravel project:

```
composer create-project laravel/laravel scholarship-
```

    -2. Create models and migrations:

```
php artisan make:model Student -m
php artisan make:model Scholarship -m
php artisan make:model StudentScholarship -m
```

    -3. Edit migrations as described in Section 1, then run:

    ```
    php artisan migrate
    ```

## In Student Model:

```php
public function scholarships() {
return $this->belongsToMany(Scholarship::class, 'student_scholarship')
->withPivot('cheque_number', 'awarded_date', 'amount_awarded')
->withTimestamps();
}

public function hasScholarshipFrom($organization) {
return $this->scholarships()->where('organization', $organization)->exists();
}

In Controller:
$student = Student::find($studentId);
if ($student->hasScholarshipFrom('SEEF')) {
return back()->withErrors('This student already received a SEEF scholarship.');
}
```

    -4. Admin Panel (Blade or React)
    Choose Blade (faster for internal tools) or React (modern UI).

### Commands:

```
php artisan make:controller StudentController --resource
php artisan make:controller ScholarshipController --resource
php artisan make:controller AssignmentController
```

    -5. UI Features (Admin Dashboard)
    - Search by University ID
    - Add/Edit/Delete Student
    - Assign Scholarship with org check
    - Export reports (PDF/Excel)
    - Alert if duplicate scholarship from same org
    - Filters: year, program, district, GPA

    -6. Testing & Validation
    - Use Laravel Form Request for validation
    - Add policies for roles
    - Write unit tests using PHPUnit

    -7. Optional Enhancements
    - Authentication (Laravel Breeze/Fortify)
    - Audit logs
    - Cheque printing record
    - Mobile responsive UI (Tailwind CSS)

    -8. Laravel + React SPA Setup (Modern Web App)

# To create a modern Single Page Application (SPA) using Laravel as backend and React as frontend:

## Step 1: Install Laravel Project (if not already)

```
composer create-project laravel/laravel scholarship-system
```

## Step 2: Install Laravel Breeze with React

```
composer require laravel/breeze --dev
php artisan breeze:install react
npm install && npm run dev
```

## Step 3: Setup API Routes

Define API routes in routes/api.php for students, scholarships, and assignments.
Example:
Route::apiResource('students', StudentController::class);

## Step 4: Create Controllers

```
php artisan make:controller API/StudentController --api
php artisan make:controller API/ScholarshipController --api
```

## Step 5: Build React Components (resources/js)

-   Dashboard.jsx
-   StudentList.jsx
-   ScholarshipForm.jsx
-   AssignmentForm.jsx

Use Axios for API requests and Tailwind CSS for styling.

## Step 6: Protect Routes with Middleware

Use Sanctum for token authentication:

```
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

## Step 7: Run the App

Backend:
`php artisan serve`
Frontend:
`npm run dev`

Now you have a decoupled Laravel + React application to manage scholarships securely with a modern interface.

## 9. Annual Scholarship Awarding and Result Tracking

In the scholarship system, each scholarship is awarded yearly and must be linked to the student's academic performance (GPA or percentage) of that same year.

## Step 1: Update student_scholarship Table

Add a new column in the migration or via a migration file:

-   academic_year (YEAR): to specify which academic year's result was used.

## Step 2: Record GPA/Percentage Per Year

Create a new table to store yearly performance:

Table: academic_performances

-   id (BIGINT, Primary Key)
-   student_id (Foreign Key)
-   academic_year (YEAR)
-   gpa (DECIMAL)
-   created_at / updated_at

## Step 3: Associate Performance with Scholarship

When assigning a scholarship, reference the student’s GPA of the same year.
Ensure form logic and validations confirm that a student’s GPA exists for the academic_year before allowing scholarship assignment.

## Step 4: Modify Scholarship Assignment Logic

In your controller, when assigning a scholarship:

Check:

-   GPA of the given year is available
-   Scholarship hasn’t already been awarded to this student for the same year

## Step 5: UI Features

-   Yearly GPA input form (by program office)
-   GPA chart per student (optional)
-   Filter by year in all scholarship reports

This allows the system to analyze, report, and verify performance-linked scholarships annually.
