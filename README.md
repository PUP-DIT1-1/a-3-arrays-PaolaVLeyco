import java.util.Scanner;

public class StudentRecordSystem {
    // Fixed-size arrays to store 10 students' names and grades
    private static final int MAX_STUDENTS = 10;
    private static String[] studentNames = new String[MAX_STUDENTS];
    private static double[] studentGrades = new double[MAX_STUDENTS];
    private static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.println("=== STUDENT RECORD ARRAY SYSTEM ===");
        
        // 1. Input student records
        inputStudentRecords();
        
        // 2. Compute and display average grade
        double average = computeAverageGrade();
        System.out.printf("\nAVERAGE GRADE OF ALL STUDENTS: %.2f%n", average);
        
        // 3. Sort and display grades (ascending, with name pairing)
        sortRecordsByGradeAscending();
        System.out.println("\nSTUDENT RECORDS SORTED BY GRADE (ASCENDING):");
        displaySortedRecords();
        
        // 4. Search for a student
        searchForStudent();
        
        scanner.close();
    }

    // Input 10 student names and valid grades (0-100)
    private static void inputStudentRecords() {
        for (int i = 0; i < MAX_STUDENTS; i++) {
            System.out.printf("\n--- STUDENT %d ---%n", (i + 1));
            
            // Input name
            System.out.print("Enter name: ");
            studentNames[i] = scanner.nextLine().trim();
            
            // Input and validate grade
            while (true) {
                System.out.print("Enter grade (0-100): ");
                if (scanner.hasNextDouble()) {
                    double grade = scanner.nextDouble();
                    if (grade >= 0 && grade <= 100) {
                        studentGrades[i] = grade;
                        scanner.nextLine(); // Consume leftover newline
                        break;
                    } else {
                        System.out.println("Error: Grade must be between 0 and 100.");
                    }
                } else {
                    System.out.println("Error: Invalid input. Enter a numeric value.");
                    scanner.next(); // Clear invalid input
                }
            }
        }
    }

    // Calculate average of all grades
    private static double computeAverageGrade() {
        double total = 0.0;
        for (double grade : studentGrades) {
            total += grade;
        }
        return total / MAX_STUDENTS;
    }

    // Sort grades ascending while maintaining name-grade association (bubble sort)
    private static void sortRecordsByGradeAscending() {
        // Use bubble sort on paired data (no collections allowed)
        for (int i = 0; i < MAX_STUDENTS - 1; i++) {
            for (int j = 0; j < MAX_STUDENTS - i - 1; j++) {
                if (studentGrades[j] > studentGrades[j + 1]) {
                    // Swap grades
                    double tempGrade = studentGrades[j];
                    studentGrades[j] = studentGrades[j + 1];
                    studentGrades[j + 1] = tempGrade;
                    
                    // Swap corresponding names
                    String tempName = studentNames[j];
                    studentNames[j] = studentNames[j + 1];
                    studentNames[j + 1] = tempName;
                }
            }
        }
    }

    // Display sorted records
    private static void displaySortedRecords() {
        for (int i = 0; i < MAX_STUDENTS; i++) {
            System.out.printf("Name: %-15s Grade: %.2f%n", studentNames[i], studentGrades[i]);
        }
    }

    // Search for student by name (case-insensitive)
    private static void searchForStudent() {
        System.out.print("\nEnter student name to search: ");
        String target = scanner.nextLine().trim().toLowerCase();
        boolean found = false;

        for (int i = 0; i < MAX_STUDENTS; i++) {
            if (studentNames[i].toLowerCase().equals(target)) {
                System.out.printf("FOUND - Name: %s | Grade: %.2f | Original Index: %d%n",
                        studentNames[i], studentGrades[i], (i + 1));
                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("STUDENT NOT FOUND IN RECORDS.");
        }
    }
}
