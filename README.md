<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

# **Transaction Processing System**
#####BY: Sherwin D. Dimaano

##**Description / Overview**
The **Transaction Processing System** is a simple Laravel-based web application designed to manage student information. It supports adding, viewing, editing, and deleting student records through a clean and user-friendly interface. This project demonstrates the use of MVC architecture, Blade templating, and Eloquent ORM as part of the Midterm Examination – Assignment 3 Markdown Documentation.

---

## **Objectives**
- Develop a functional Laravel web application using MVC architecture.  
- Implement CRUD operations for student data management.  
- Demonstrate skills using Blade templates, routes, controllers, and Eloquent ORM.  
- Build a basic transaction-based system with proper documentation.  

---

## **Features / Functionality**
- Add Student: Register new student information.  
- View Students List: Display all students in a tabular format.  
- View Student Details: Click a student's name to see detailed info.  
- Edit Student: Update existing student information.  
- Delete Student: Remove a student from the system (with confirmation).  
- Section Relationship: Each student is linked to a section (if available).

## **Installation Instructions**

###1. Clone the Project
###2. Install Dependencies
####- composer install
####- npm install
###3. Copy Environment File & Generate Key
###4. Configure Database
####-Edit the .env file and update:
###5. Then run migrations.
###6. Run the Application
###7. Access the system at:
####http://127.0.0.1:8000

## **Usage**
###- Go to the Students page.
###- Click Add Student to register a new student.
###- View the list of students on the main table.
###- Click a student’s name to view detailed info.
###- Use Edit or Delete for updates or removal.

##Screenshots or Code Snippets
###index.blade.php - code snippet
```php
@extends('layouts.app')

@section('content')
<h1>Students</h1>

<a href="{{ route('students.create') }}" style="display:inline-block; margin-bottom:1rem; background:#2d3748; color:white; padding:0.5rem 1rem; border-radius:4px; text-decoration:none;">Add Student</a>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>ID Number</th>
            <th>Section</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        @foreach($students as $student)
        <tr>
            <td><a href="{{ route('students.show', $student) }}">{{ $student->name }}</a></td>
            <td>{{ $student->id_number }}</td>
            <td>{{ $student->section->name ?? 'N/A' }}</td>
            <td>
                <a href="{{ route('students.edit', $student) }}">Edit</a> |
                <form action="{{ route('students.destroy', $student) }}" method="POST" style="display:inline;">
                    @csrf
                    @method('DELETE')
                    <button onclick="return confirm('Delete this student?')" type="submit" style="background:none; border:none; color:#e53e3e; cursor:pointer;">Delete</button>
                </form>
            </td>
        </tr>
        @endforeach
    </tbody>
</table>
@endsection
```
###create.blade.php - code snippet
```php
@extends('layouts.app')

@section('content')
<h1>Create Student</h1>

<form method="POST" action="{{ route('students.store') }}">
    @csrf

    <label>Name:</label>
    <input type="text" name="name" value="{{ old('name') }}">
    @error('name')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <label>ID Number:</label>
    <input type="text" name="id_number" value="{{ old('id_number') }}">
    @error('id_number')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <label>Section:</label>
    <select name="section_id">
        <option value="">Select Section</option>
        @foreach($sections as $section)
            <option value="{{ $section->id }}" {{ old('section_id') == $section->id ? 'selected' : '' }}>
                {{ $section->name }}
            </option>
        @endforeach
    </select>
    @error('section_id')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <button type="submit">Save</button>
</form>

<a href="{{ route('students.index') }}" style="display:inline-block; margin-top:1rem; color:#2d3748;">Back to Students</a>
@endsection
```
###edit.blade.php - code snippet
```php
@extends('layouts.app')

@section('content')
<h1>Edit Student</h1>

<form method="POST" action="{{ route('students.update', $student) }}">
    @csrf
    @method('PUT')

    <label>Name:</label>
    <input type="text" name="name" value="{{ old('name', $student->name) }}">
    @error('name')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <label>ID Number:</label>
    <input type="text" name="id_number" value="{{ old('id_number', $student->id_number) }}">
    @error('id_number')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <label>Section:</label>
    <select name="section_id">
        <option value="">Select Section</option>
        @foreach($sections as $section)
            <option value="{{ $section->id }}" 
                {{ (old('section_id', $student->section_id) == $section->id) ? 'selected' : '' }}>
                {{ $section->name }}
            </option>
        @endforeach
    </select>
    @error('section_id')<div style="color:#e53e3e;">{{ $message }}</div>@enderror

    <button type="submit">Update</button>
</form>

<a href="{{ route('students.index') }}" style="display:inline-block; margin-top:1rem; color:#2d3748;">Back to Students</a>
@endsection
```

###show.blade.php - code snippet
```php
@extends('layouts.app')

@section('content')
<h1>Student: {{ $student->name }}</h1>
<p>ID Number: {{ $student->id_number }}</p>
<p>Section: {{ $student->section->name ?? 'N/A' }}</p>

<a href="{{ route('students.index') }}">Back to Students</a>

@endsection
```
## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## Contributors

Sherwin Dimaano - Developer

Mechaella Ecolin - Collaborator

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.


