# My-First-Project
My first project in GitHub
import java.sql.*;
import java.util.Scanner;

public class StudentDBMS {

    static final String URL = "jdbc:mysql://localhost:3306/student_db";
    static final String USER = "root";
    static final String PASSWORD = "your_password";

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {

        try {
            Connection con = DriverManager.getConnection(URL, USER, PASSWORD);

            while (true) {
                System.out.println("\n===== STUDENT DATABASE MANAGEMENT SYSTEM =====");
                System.out.println("1. Add Student");
                System.out.println("2. View Students");
                System.out.println("3. Search Student");
                System.out.println("4. Update Student");
                System.out.println("5. Delete Student");
                System.out.println("6. Exit");

                System.out.print("Enter your choice: ");
                int choice = sc.nextInt();

                switch (choice) {
                    case 1:
                        addStudent(con);
                        break;
                    case 2:
                        viewStudents(con);
                        break;
                    case 3:
                        searchStudent(con);
                        break;
                    case 4:
                        updateStudent(con);
                        break;
                    case 5:
                        deleteStudent(con);
                        break;
                    case 6:
                        System.out.println("Thank you!");
                        con.close();
                        return;
                    default:
                        System.out.println("Invalid choice!");
                }
            }

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }

    // Add student
    static void addStudent(Connection con) throws SQLException {
        System.out.print("Enter ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Age: ");
        int age = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Course: ");
        String course = sc.nextLine();

        System.out.print("Enter Marks: ");
        double marks = sc.nextDouble();

        String sql = "INSERT INTO students VALUES (?, ?, ?, ?, ?)";

        PreparedStatement ps = con.prepareStatement(sql);
        ps.setInt(1, id);
        ps.setString(2, name);
        ps.setInt(3, age);
        ps.setString(4, course);
        ps.setDouble(5, marks);

        ps.executeUpdate();

        System.out.println("Student added successfully!");
    }

    // View all students
    static void viewStudents(Connection con) throws SQLException {
        String sql = "SELECT * FROM students";

        Statement st = con.createStatement();
        ResultSet rs = st.executeQuery(sql);

        System.out.println("\nID\tName\tAge\tCourse\tMarks");

        while (rs.next()) {
            System.out.println(
                rs.getInt("id") + "\t" +
                rs.getString("name") + "\t" +
                rs.getInt("age") + "\t" +
                rs.getString("course") + "\t" +
                rs.getDouble("marks")
            );
        }
    }

    // Search student
    static void searchStudent(Connection con) throws SQLException {
        System.out.print("Enter Student ID: ");
        int id = sc.nextInt();

        String sql = "SELECT * FROM students WHERE id = ?";

        PreparedStatement ps = con.prepareStatement(sql);
        ps.setInt(1, id);

        ResultSet rs = ps.executeQuery();

        if (rs.next()) {
            System.out.println("ID: " + rs.getInt("id"));
            System.out.println("Name: " + rs.getString("name"));
            System.out.println("Age: " + rs.getInt("age"));
            System.out.println("Course: " + rs.getString("course"));
            System.out.println("Marks: " + rs.getDouble("marks"));
        } else {
            System.out.println("Student not found!");
        }
    }

    // Update student
    static void updateStudent(Connection con) throws SQLException {
        System.out.print("Enter Student ID to update: ");
        int id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter new Name: ");
        String name = sc.nextLine();

        System.out.print("Enter new Age: ");
        int age = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter new Course: ");
        String course = sc.nextLine();

        System.out.print("Enter new Marks: ");
        double marks = sc.nextDouble();

        String sql = "UPDATE students SET name=?, age=?, course=?, marks=? WHERE id=?";

        PreparedStatement ps = con.prepareStatement(sql);
        ps.setString(1, name);
        ps.setInt(2, age);
        ps.setString(3, course);
        ps.setDouble(4, marks);
        ps.setInt(5, id);

        int rows = ps.executeUpdate();

        if (rows > 0)
            System.out.println("Student updated successfully!");
        else
            System.out.println("Student not found!");
    }

    // Delete student
    static void deleteStudent(Connection con) throws SQLException {
        System.out.print("Enter Student ID to delete: ");
        int id = sc.nextInt();

        String sql = "DELETE FROM students WHERE id = ?";

        PreparedStatement ps = con.prepareStatement(sql);
        ps.setInt(1, id);

        int rows = ps.executeUpdate();

        if (rows > 0)
            System.out.println("Student deleted successfully!");
        else
            System.out.println("Student not found!");
    }
}
