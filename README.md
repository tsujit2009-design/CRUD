# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```Python
1.myproject/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('bookapp.urls')),
]

2.bookapp/models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    roll_no = models.CharField(max_length=20, unique=True)
    email = models.EmailField()
    department = models.CharField(max_length=100)
    age = models.IntegerField()

    def __str__(self):
        return self.name

3.bookapp/views.py
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def student_list(request):
    students = Student.objects.all()
    return render(request, 'bookapp/list.html', {'students': students})

def student_create(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            roll_no=request.POST['roll_no'],
            email=request.POST['email'],
            department=request.POST['department'],
            age=request.POST['age'],
        )
        return redirect('student_list')
    return render(request, 'bookapp/form.html', {'title': 'Add Student'})

def student_update(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.roll_no = request.POST['roll_no']
        student.email = request.POST['email']
        student.department = request.POST['department']
        student.age = request.POST['age']
        student.save()
        return redirect('student_list')
    return render(request, 'bookapp/form.html', {'student': student, 'title': 'Edit Student'})

def student_delete(request, pk):
    student = get_object_or_404(Student, pk=pk)
    if request.method == 'POST':
        student.delete()
        return redirect('student_list')
    return render(request, 'bookapp/confirm_delete.html', {'student': student})

4.bookapp/urls.py(create this file)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.student_list, name='student_list'),
    path('add/', views.student_create, name='student_create'),
    path('edit/<int:pk>/', views.student_update, name='student_update'),
    path('delete/<int:pk>/', views.student_delete, name='student_delete'),
]

```


## OUTPUT
<img width="1427" height="1001" alt="Screenshot 2026-12-07 101507" src="https://github.com/user-attachments/assets/0050740c-3946-4f12-b3b5-59619a60da1b" />

<img width="1917" height="1017" alt="Screenshot 2026-12-07 101541" src="https://github.com/user-attachments/assets/28eec040-95f4-4278-837d-92e894b93159" />

<img width="1917" height="1015" alt="Screenshot 2026-12-07 101655" src="https://github.com/user-attachments/assets/becbefef-bef6-498e-8fd7-d90377b83e44" />

<img width="1917" height="1016" alt="Screenshot 2026-12-07 101719" src="https://github.com/user-attachments/assets/3a08edff-fc90-4b7f-b60c-155dcdd39cbf" />

<img width="1203" height="635" alt="image" src="https://github.com/user-attachments/assets/1ddeb64c-15f4-4ad5-a2eb-f2536aba48db" />

<img width="1355" height="711" alt="image" src="https://github.com/user-attachments/assets/6fe57fca-5c74-4dac-b7f2-cf37c01318bb" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


