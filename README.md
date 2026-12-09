import tkinter as tk
from tkinter import ttk, messagebox, filedialog
import csv
import re

# ==========================================
# 1. SUBJECT DATABASE FOR 8 SEMESTERS
# ==========================================

SUBJECTS = {
    1: [
        ("BMATS101", "Mathematics", 4),
        ("BPHYS102", "Physics", 4),
        ("BPOPS103", "Programming", 4),
        ("BESC104", "Electronics", 3),
        ("BIDTK105", "Design Thinking", 3)
    ],
    2: [
        ("BMATS201", "Mathematics", 4),
        ("BCHES202", "Chemistry", 4),
        ("BES203", "Electrical Engineering", 4),
        ("BCS204", "Python Programming", 3),
        ("BENG205", "English", 3)
    ],
    3: [
        ("BCS301", "Data Structures", 4),
        ("BCS302", "DDCO", 4),
        ("BCS303", "Digital Electronics", 4),
        ("BCS304", "Discrete Mathematics", 3),
        ("BCS305", "OOP with Java", 3)
    ],
    4: [
        ("BCS401", "Operating Systems", 4),
        ("BCS402", "Database Management", 4),
        ("BCS403", "Computer Networks", 4),
        ("BCS404", "Analysis of Algorithms", 3),
        ("BCS405", "Software Engineering", 3)
    ],
    5: [
        ("BCS501", "Web Technology", 4),
        ("BCS502", "Artificial Intelligence", 4),
        ("BCS503", "Machine Learning", 4),
        ("BCS504", "Cloud Computing", 3),
        ("BCS505", "Data Analytics", 3)
    ],
    6: [
        ("BCS601", "Computer Graphics", 4),
        ("BCS602", "Cyber Security", 4),
        ("BCS603", "Big Data", 4),
        ("BCS604", "Mobile Computing", 3),
        ("BCS605", "Project Work", 3)
    ],
    7: [
        ("BCS701", "Deep Learning", 4),
        ("BCS702", "Internet of Things", 4),
        ("BCS703", "Blockchain", 4),
        ("BCS704", "Data Mining", 3),
        ("BCS705", "Mini Project", 3)
    ],
    8: [
        ("BCS801", "Major Project", 4),
        ("BCS802", "Internship", 4),
        ("BCS803", "Professional Elective", 4),
        ("BCS804", "Seminar", 3),
        ("BCS805", "Project Viva", 3)
    ]
}


# ==========================================
# 2. STUDENT NAMES
# ==========================================

boy_names = [
    "Aarav", "Aditya", "Arun", "Akash", "Abhishek",
    "Ajay", "Nandha", "Ashwin", "Bharath", "Chetan",
    "Darshan", "Deepak", "Dhanush", "Gagan", "Ganesh",
    "Harish", "Karthik", "Krishna", "Manoj", "Naveen",
    "Nikhil", "Pavan", "Pradeep", "Rahul", "Rajesh",
    "Rakesh", "Rohan", "Rohit", "Sanjay", "Sathish",
    "Shashank", "Siddharth", "Suraj", "Tarun", "Tejas",
    "Uday", "Varun", "Vijay", "Vikram", "Yash"
]

girl_names = [
    "Aadhya", "Aishwarya", "Akshara", "Amrutha", "Ananya",
    "Anjali", "Aparna", "Bhavana", "Chaitra", "Deepika",
    "Divya", "Harini", "Hasini", "Ishita", "Kavya",
    "Keerthana", "Lakshmi", "Madhuri", "Meghana", "Monisha",
    "Nandini", "Navya", "Neha", "Pallavi", "Pooja",
    "Pranavi", "Priya", "Rakshitha", "Ramya", "Sahana",
    "Sanjana", "Shreya", "Sneha", "Soundarya", "Sravya",
    "Tanvi", "Vaishnavi", "Varsha", "Vidya", "Yashaswini"
]


# ==========================================
# 3. GENERATE 80 STUDENT RECORDS
# ==========================================

DATA = {}

for i in range(1, 81):
    usn = f"1CR25AD{i:03d}"

    if i <= 40:
        student_name = boy_names[i - 1]
    else:
        student_name = girl_names[i - 41]

    student = {
        "name": student_name,
        "semesters": {}
    }

    for sem in range(1, 9):
        subjects = []

        for j, (code, name, credits) in enumerate(SUBJECTS[sem]):
            # Generate sample marks between 35 and 100
            marks = 35 + ((i * 7 + sem * 11 + j * 13) % 66)
            subjects.append((code, name, credits, marks))

        student["semesters"][sem] = subjects

    DATA[usn] = student


# ==========================================
# 4. GRADE CALCULATION
# ==========================================

def grade(total):
    if total >= 90:
        return "O", 10
    elif total >= 80:
        return "A+", 9
    elif total >= 70:
        return "A", 8
    elif total >= 60:
        return "B+", 7
    elif total >= 55:
        return "B", 6
    elif total >= 50:
        return "C", 5
    elif total >= 40:
        return "P", 4
    else:
        return "F", 0


# ==========================================
# 5. CALCULATE SEMESTER RESULT
# ==========================================

def calculate_result(rows):
    result = []
    credits = 0
    points = 0
    passed = True

    for code, subject, cr, total in rows:
        g, gp = grade(total)
        status = "PASS" if g != "F" else "FAIL"

        if status == "FAIL":
            passed = False

        credits += cr
        points += cr * gp
        result.append((code, subject, cr, total, g, status))

    sgpa = round(points / credits, 2) if credits else 0
    final = "PASS" if passed else "FAIL"

    return result, sgpa, final


# ==========================================
# 6. GET STUDENT RESULT
# ==========================================

def get_result():
    usn = usn_entry.get().strip().upper()
    sem = sem_box.get()

    # Validate USN
    if not re.match(r"^[1-4][A-Z]{2}\d{2}[A-Z]{2,3}\d{3}$", usn):
        messagebox.showerror("Error", "Invalid USN")
        return

    # Check student availability
    if usn not in DATA or not sem:
        messagebox.showerror("Error", "Student or semester not available")
        return

    sem = int(sem)
    student = DATA[usn]

    if sem not in student["semesters"]:
        messagebox.showerror("Error", "Semester not available")
        return

    # Calculate selected semester result
    rows = student["semesters"][sem]
    result, sgpa, final = calculate_result(rows)

    # Display subject result
    table.delete(*table.get_children())

    for row in result:
        table.insert("", "end", values=row)

    name_label.config(
        text=f"Name: {student['name']} | USN: {usn} | Semester: {sem}"
    )
    sgpa_label.config(text=f"SGPA: {sgpa}")
    status_label.config(
        text=f"Result: {final}",
        fg="green" if final == "PASS" else "red"
    )

    # Display semester history
    history_table.delete(*history_table.get_children())

    for s in sorted(student["semesters"]):
        old_rows = student["semesters"][s]
        old_result, old_sgpa, old_status = calculate_result(old_rows)
        history_table.insert("", "end", values=(s, old_sgpa, old_status))

    # Prepare CSV data
    current_result.clear()
    current_result.extend([
        ["VTU RESULT EXTRACTION APP"],
        ["USN", usn],
        ["Name", student["name"]],
        ["Semester", sem],
        ["SGPA", sgpa],
        ["Result", final],
        [],
        ["Code", "Subject", "Credits", "Total", "Grade", "Status"]
    ])
    current_result.extend(result)


# ==========================================
# 7. SAVE RESULT AS CSV
# ==========================================

def save_result():
    if not current_result:
        messagebox.showerror("Error", "Please get the result first")
        return

    path = filedialog.asksaveasfilename(
        defaultextension=".csv",
        filetypes=[("CSV Files", "*.csv")],
        initialfile="VTU_Result.csv"
    )

    if path:
        with open(path, "w", newline="", encoding="utf-8") as f:
            writer = csv.writer(f)
            writer.writerows(current_result)

        messagebox.showinfo("Success", "Result saved successfully")


# ==========================================
# 8. CLEAR RESULT
# ==========================================

def clear_result():
    usn_entry.delete(0, tk.END)
    sem_box.set("")
    table.delete(*table.get_children())
    history_table.delete(*history_table.get_children())

    name_label.config(text="")
    sgpa_label.config(text="SGPA:")
    status_label.config(text="Result:", fg="black")
    current_result.clear()


# ==========================================
# 9. MAIN GUI WINDOW
# ==========================================

root = tk.Tk()
root.title("VTU Result Extraction App")
root.geometry("950x720")
root.configure(bg="#f2f5f8")


# ==========================================
# 10. HEADING
# ==========================================

tk.Label(
    root,
    text="VTU RESULT EXTRACTION APP",
    font=("Arial", 22, "bold"),
    bg="#0f567f",
    fg="white",
    pady=15
).pack(fill="x")


# ==========================================
# 11. INPUT FRAME
# ==========================================

frame = tk.Frame(root, bg="white", pady=20, padx=15)
frame.pack(pady=15)

tk.Label(
    frame,
    text="Enter USN:",
    font=("Arial", 11, "bold"),
    bg="white"
).grid(row=0, column=0, padx=5)

usn_entry = tk.Entry(frame, width=20, font=("Arial", 11))
usn_entry.grid(row=0, column=1, padx=10)

tk.Label(
    frame,
    text="Semester:",
    font=("Arial", 11, "bold"),
    bg="white"
).grid(row=0, column=2, padx=5)

sem_box = ttk.Combobox(
    frame,
    values=[1, 2, 3, 4, 5, 6, 7, 8],
    width=10,
    state="readonly"
)
sem_box.grid(row=0, column=3, padx=10)


# ==========================================
# 12. BUTTONS
# ==========================================

tk.Button(
    frame,
    text="Get Result",
    command=get_result,
    bg="#0f567f",
    fg="white",
    font=("Arial", 10, "bold"),
    width=12
).grid(row=0, column=4, padx=5)

tk.Button(
    frame,
    text="Clear",
    command=clear_result,
    bg="#d9534f",
    fg="white",
    font=("Arial", 10, "bold"),
    width=10
).grid(row=0, column=5, padx=5)


# ==========================================
# 13. STUDENT DETAILS
# ==========================================

name_label = tk.Label(
    root,
    text="",
    font=("Arial", 12, "bold"),
    bg="#f2f5f8"
)
name_label.pack(pady=8)


# ==========================================
# 14. RESULT TABLE
# ==========================================

tk.Label(
    root,
    text="STUDENT SEMESTER RESULT",
    font=("Arial", 13, "bold"),
    bg="#f2f5f8"
).pack(pady=5)

columns = ("Code", "Subject", "Credits", "Total", "Grade", "Status")

table = ttk.Treeview(
    root,
    columns=columns,
    show="headings",
    height=5
)

for col in columns:
    table.heading(col, text=col)
    table.column(col, width=140, anchor="center")

table.pack(pady=10, padx=15)


# ==========================================
# 15. SGPA AND FINAL RESULT
# ==========================================

sgpa_label = tk.Label(
    root,
    text="SGPA:",
    font=("Arial", 13, "bold"),
    bg="#f2f5f8"
)
sgpa_label.pack(pady=5)

status_label = tk.Label(
    root,
    text="Result:",
    font=("Arial", 13, "bold"),
    bg="#f2f5f8"
)
status_label.pack(pady=5)


# ==========================================
# 16. SEMESTER HISTORY
# ==========================================

tk.Label(
    root,
    text="SEMESTER HISTORY",
    font=("Arial", 13, "bold"),
    bg="#f2f5f8"
).pack(pady=8)

history_columns = ("Semester", "SGPA", "Result")

history_table = ttk.Treeview(
    root,
    columns=history_columns,
    show="headings",
    height=4
)

for col in history_columns:
    history_table.heading(col, text=col)
    history_table.column(col, width=180, anchor="center")

history_table.pack(pady=5)


# ==========================================
# 17. SAVE CSV BUTTON
# ==========================================

current_result = []

tk.Button(
    root,
    text="Save Result (CSV)",
    command=save_result,
    bg="#a6ce39",
    fg="black",
    font=("Arial", 11, "bold"),
    width=22
).pack(pady=15)


# ==========================================
# 18. FOOTER
# ==========================================

tk.Label(
    root,
    text="Mini Project - VTU Result Extraction App",
    font=("Arial", 9),
    bg="#f2f5f8",
    fg="gray"
).pack(side="bottom", pady=8)


# ==========================================
# 19. RUN APPLICATION
# ==========================================

root.mainloop()
