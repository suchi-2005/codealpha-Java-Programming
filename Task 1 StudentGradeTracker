import java.util.ArrayList;
import java.util.Comparator;
import java.util.Scanner;

public class StudentGradeTracker {
    private static final Scanner sc = new Scanner(System.in);
    private static final ArrayList<Student> students = new ArrayList<>();

    private static class Student {
        String name;
        String rollNo;
        double[] marks;

        Student(String name, String rollNo, double[] marks) {
            this.name = name;
            this.rollNo = rollNo;
            this.marks = marks;
        }

        double average() {
            double total = 0;
            for (double mark : marks) total += mark;
            return total / marks.length;
        }

        double highest() {
            double value = marks[0];
            for (double mark : marks) value = Math.max(value, mark);
            return value;
        }

        double lowest() {
            double value = marks[0];
            for (double mark : marks) value = Math.min(value, mark);
            return value;
        }

        String grade() {
            double avg = average();
            if (avg >= 90) return "A+";
            if (avg >= 80) return "A";
            if (avg >= 70) return "B";
            if (avg >= 60) return "C";
            if (avg >= 50) return "D";
            return "F";
        }
    }

    private static int readInt(String prompt, int min, int max) {
        while (true) {
            System.out.print(prompt);
            try {
                int value = Integer.parseInt(sc.nextLine().trim());
                if (value >= min && value <= max) return value;
            } catch (NumberFormatException ignored) { }
            System.out.println("Enter a whole number between " + min + " and " + max + ".");
        }
    }

    private static double readMark(String prompt) {
        while (true) {
            System.out.print(prompt);
            try {
                double value = Double.parseDouble(sc.nextLine().trim());
                if (Double.isFinite(value) && value >= 0 && value <= 100) return value;
            } catch (NumberFormatException ignored) { }
            System.out.println("Enter a mark from 0 to 100.");
        }
    }

    private static void addStudent() {
        System.out.print("Student name: ");
        String name = sc.nextLine().trim();
        if (name.isEmpty()) {
            System.out.println("Name cannot be empty.");
            return;
        }
        System.out.print("Roll number: ");
        String roll = sc.nextLine().trim();
        if (roll.isEmpty()) {
            System.out.println("Roll number cannot be empty.");
            return;
        }
        for (Student s : students) {
            if (s.rollNo.equalsIgnoreCase(roll)) {
                System.out.println("That roll number already exists.");
                return;
            }
        }

        int count = readInt("Number of subjects (1-10): ", 1, 10);
        double[] marks = new double[count];
        for (int i = 0; i < count; i++) {
            marks[i] = readMark("Mark for subject " + (i + 1) + ": ");
        }
        students.add(new Student(name, roll, marks));
        System.out.println("Student added successfully.");
    }

    private static void displayStudent(Student s) {
        System.out.printf("%-15s %-12s %8.2f %8.2f %8.2f %-5s%n",
                s.name, s.rollNo, s.average(), s.highest(), s.lowest(), s.grade());
    }

    private static void listStudents() {
        if (students.isEmpty()) {
            System.out.println("No student records available.");
            return;
        }
        System.out.printf("%-15s %-12s %8s %8s %8s %-5s%n",
                "Name", "Roll No", "Average", "Highest", "Lowest", "Grade");
        System.out.println("----------------------------------------------------------------");
        for (Student s : students) displayStudent(s);
    }

    private static void searchStudent() {
        System.out.print("Enter roll number: ");
        String roll = sc.nextLine().trim();
        for (Student s : students) {
            if (s.rollNo.equalsIgnoreCase(roll)) {
                System.out.println("Student found:");
                System.out.printf("%-15s %-12s %8s %8s %8s %-5s%n",
                        "Name", "Roll No", "Average", "Highest", "Lowest", "Grade");
                displayStudent(s);
                System.out.print("Subject marks: ");
                for (int i = 0; i < s.marks.length; i++) {
                    System.out.printf("S%d=%.2f ", i + 1, s.marks[i]);
                }
                System.out.println();
                return;
            }
        }
        System.out.println("Student not found.");
    }

    private static void classReport() {
        if (students.isEmpty()) {
            System.out.println("No student records available.");
            return;
        }
        Student top = students.stream().max(Comparator.comparingDouble(Student::average)).orElseThrow();
        Student low = students.stream().min(Comparator.comparingDouble(Student::average)).orElseThrow();
        double classAverage = students.stream().mapToDouble(Student::average).average().orElse(0);
        long passed = students.stream().filter(s -> s.average() >= 50).count();

        System.out.println("\n========== CLASS SUMMARY ==========");
        System.out.println("Total students : " + students.size());
        System.out.printf("Class average  : %.2f%n", classAverage);
        System.out.println("Highest average: " + top.name + " (" + String.format("%.2f", top.average()) + ")");
        System.out.println("Lowest average : " + low.name + " (" + String.format("%.2f", low.average()) + ")");
        System.out.println("Passed         : " + passed);
        System.out.println("Failed         : " + (students.size() - passed));
        System.out.println("===================================");
    }

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n===== STUDENT GRADE TRACKER =====");
            System.out.println("1. Add student");
            System.out.println("2. View all students");
            System.out.println("3. Search student by roll number");
            System.out.println("4. Class summary report");
            System.out.println("5. Exit");
            int choice = readInt("Choose an option: ", 1, 5);
            switch (choice) {
                case 1 -> addStudent();
                case 2 -> listStudents();
                case 3 -> searchStudent();
                case 4 -> classReport();
                case 5 -> {
                    System.out.println("Thank you for using Student Grade Tracker.");
                    return;
                }
            }
        }
    }
}
