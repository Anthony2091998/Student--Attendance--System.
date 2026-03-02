import json
import os

# ===============================
# STUDENT CLASS
# ===============================

class Student:
    def _init_(self, student_id, name):
        self.student_id = student_id
        self.name = name

    def to_dict(self):
        return {
            "student_id": self.student_id,
            "name": self.name
        }

    def _str_(self):
        return f"{self.student_id} - {self.name}"


# ===============================
# ATTENDANCE SESSION CLASS
# ===============================

class AttendanceSession:
    def _init_(self, session_name):
        self.session_name = session_name
        self.attendance = {}  # student_id: "Present" or "Absent"

    def mark_attendance(self, students):
        if not students:
            print("No students available.")
            return

        print(f"\nMarking attendance for {self.session_name}")
        for student in students:
            while True:
                status = input(f"Is {student.name} present? (y/n): ").lower()
                if status in ["y", "n"]:
                    break
                print("Invalid input. Please enter y or n.")

            self.attendance[student.student_id] = (
                "Present" if status == "y" else "Absent"
            )

    def generate_report(self, students):
        print(f"\nAttendance Report for {self.session_name}")
        print("----------------------------------")

        present_count = 0

        for student in students:
            status = self.attendance.get(student.student_id, "Absent")
            print(f"{student.name}: {status}")

            if status == "Present":
                present_count += 1

        total = len(students)
        print("----------------------------------")
        print(f"Total Students: {total}")
        print(f"Present: {present_count}")
        print(f"Absent: {total - present_count}")


# ===============================
# GLOBAL DATA
# ===============================

students = []
DATA_FILE = "students.json"


# ===============================
# FILE HANDLING
# ===============================

def save_students():
    with open(DATA_FILE, "w") as file:
        json.dump([student.to_dict() for student in students], file)
    print("Students saved successfully.")


def load_students():
    if not os.path.exists(DATA_FILE):
        return

    with open(DATA_FILE, "r") as file:
        data = json.load(file)
        for item in data:
            students.append(Student(item["student_id"], item["name"]))


# ===============================
# STUDENT MANAGEMENT
# ===============================

def add_student():
    student_id = input("Enter student ID: ").strip()

    # Check for duplicate ID
    for student in students:
        if student.student_id == student_id:
            print("Student ID already exists.")
            return

    name = input("Enter student name: ").strip()

    if not student_id or not name:
        print("Student ID and Name cannot be empty.")
        return

    students.append(Student(student_id, name))
    print("Student added successfully.")


def view_students():
    if not students:
        print("No students found.")
        return

    print("\nStudent List")
    print("-------------------")
    for student in students:
        print(student)


# ===============================
# SESSION MANAGEMENT
# ===============================

def create_session():
    if not students:
        print("Add students first before creating a session.")
        return

    session_name = input("Enter session name (e.g., Week1 Lecture): ").strip()

    if not session_name:
        print("Session name cannot be empty.")
        return

    session = AttendanceSession(session_name)
    session.mark_attendance(students)
    session.generate_report(students)


# ===============================
# MENU SYSTEM
# ===============================

def menu():
    load_students()

    while True:
        print("\n===== STUDENT ATTENDANCE SYSTEM =====")
        print("1. Add Student")
        print("2. View Students")
        print("3. Create Attendance Session")
        print("4. Save Students")
        print("5. Exit")

        choice = input("Choose an option (1-5): ")

        if choice == "1":
            add_student()
        elif choice == "2":
            view_students()
        elif choice == "3":
            create_session()
        elif choice == "4":
            save_students()
        elif choice == "5":
            save_students()
            print("Exiting program...")
            break
        else:
            print("Invalid choice. Please select 1-5.")


# ===============================
# RUN PROGRAM
# ===============================

if _name_ == "_main_":
    menu()# Student--Attendance--System.
