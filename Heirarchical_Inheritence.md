# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Details:
    def __init__(self, name, age, contact):
        self.name = name
        self.age = age
        self.contact = contact

    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Contact: {self.contact}")


class Employee(Details):
    def __init__(self, name, age, contact, emp_id, department, salary):
        super().__init__(name, age, contact)
        self.emp_id = emp_id
        self.department = department
        self.salary = salary

    def display_employee(self):
        print("\n--- Employee Details ---")
        self.display_details()
        print(f"Employee ID: {self.emp_id}")
        print(f"Department: {self.department}")
        print(f"Salary: {self.salary}")


class Patient(Details):
    def __init__(self, name, age, contact, patient_id, ailment):
        super().__init__(name, age, contact)
        self.patient_id = patient_id
        self.ailment = ailment

    def display_patient(self):
        print("\n--- Patient Details ---")
        self.display_details()
        print(f"Patient ID: {self.patient_id}")
        print(f"Ailment: {self.ailment}")


# Collect Employee details
print("Enter Employee Details:")
e_name = input("Name: ")
e_age = int(input("Age: "))
e_contact = input("Contact: ")
e_id = input("Employee ID: ")
e_dept = input("Department: ")
e_salary = float(input("Salary: "))

employee = Employee(e_name, e_age, e_contact, e_id, e_dept, e_salary)

# Collect Patient details
print("\nEnter Patient Details:")
p_name = input("Name: ")
p_age = int(input("Age: "))
p_contact = input("Contact: ")
p_id = input("Patient ID: ")
p_ailment = input("Ailment: ")

patient = Patient(p_name, p_age, p_contact, p_id, p_ailment)

# Display both
employee.display_employee()
patient.display_patient()

## Sample Output
<img width="336" height="639" alt="image" src="https://github.com/user-attachments/assets/fbe27456-ff26-4870-81bf-9f8c585eb8d9" />

