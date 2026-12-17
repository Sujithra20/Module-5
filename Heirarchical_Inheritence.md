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
    def __init__(self, name, age):

        self.name = name

        self.age = age

    def getName(self):

        return self.name

    def getAge(self):

        return self.age


class Employee(Details):

    def __init__(self, name, age, employee_id, department):

        super().__init__(name, age)

        self.employee_id = employee_id

        self.department = department

    def getEmployeeDetails(self):

        print("Employee Name:", self.getName())

        print("Employee Age:", self.getAge())

        print("Employee ID:", self.employee_id)

        print("Department:", self.department)


class Patient(Details):

    def __init__(self, name, age, patient_id, disease):

        super().__init__(name, age)

        self.patient_id = patient_id

        self.disease = disease

    def getPatientDetails(self):

        print("Patient Name:", self.getName())

        print("Patient Age:", self.getAge())

        print("Patient ID:", self.patient_id)

        print("Disease:", self.disease)


name = input("Enter employee name: ")

age = int(input("Enter employee age: "))

eid = input("Enter employee ID: ")

dept = input("Enter department: ")

emp = Employee(name, age, eid, dept)

print("\n--- Employee Details ---")

emp.getEmployeeDetails()

name = input("\nEnter patient name: ")

age = int(input("Enter patient age: "))

pid = input("Enter patient ID: ")

disease = input("Enter disease: ")

pat = Patient(name, age, pid, disease)

print("\n--- Patient Details ---")

pat.getPatientDetails()
## Sample Output
Enter employee name: Arun

Enter employee age: 25

Enter employee ID: E101

Enter department: IT

--- Employee Details ---

Employee Name: Arun

Employee Age: 25

Employee ID: E101

Department: IT

Enter patient name: Ravi

Enter patient age: 30

Enter patient ID: P101

Enter disease: Fever

--- Patient Details ---

Patient Name: Ravi

Patient Age: 30

Patient ID: P101

Disease: Fever
## Result
The program successfully demonstrates Hierarchical Inheritance in Python, where the two derived classes Employee and Patient inherit common attributes and methods from the base class Details.
