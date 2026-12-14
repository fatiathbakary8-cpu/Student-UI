# Student-UI
Student UI 

import javax.swing.*;
import java.awt.*;

class Student {

    private int studentId;
    private String name;
    private int age;
    private String department;
    private double GPA;

    public Student(int studentId, String name, int age,
                   String department, double GPA) {

        this.studentId = studentId;
        this.name = name;
        this.age = age;
        this.department = department;
        this.GPA = GPA;
    }

    public String displayInfo() {

        return "Student ID: " + studentId
                + "\nName: " + name
                + "\nAge: " + age
                + "\nDepartment: " + department
                + "\nGPA: " + GPA;
    }
}

public class StudentUI extends JFrame {

    private JTextField idField;
    private JTextField nameField;
    private JTextField ageField;
    private JTextField departmentField;
    private JTextField gpaField;

    public StudentUI() {

        setTitle("Student Information System");
        setSize(450, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        JPanel panel = new JPanel(new GridLayout(7, 2, 10, 10));

        panel.setBorder(
            BorderFactory.createEmptyBorder(20, 20, 20, 20)
        );

        panel.add(new JLabel("Student ID:"));
        idField = new JTextField();
        panel.add(idField);

        panel.add(new JLabel("Name:"));
        nameField = new JTextField();
        panel.add(nameField);

        panel.add(new JLabel("Age:"));
        ageField = new JTextField();
        panel.add(ageField);

        panel.add(new JLabel("Department:"));
        departmentField = new JTextField();
        panel.add(departmentField);

        panel.add(new JLabel("GPA:"));
        gpaField = new JTextField();
        panel.add(gpaField);

        JButton displayButton = new JButton("Display Student");
        panel.add(displayButton);

        JButton clearButton = new JButton("Clear");
        panel.add(clearButton);

        displayButton.addActionListener(e -> displayStudent());

        clearButton.addActionListener(e -> clearFields());

        add(panel);
    }

    private void displayStudent() {

        try {

            int id = Integer.parseInt(idField.getText());
            String name = nameField.getText();
            int age = Integer.parseInt(ageField.getText());
            String department = departmentField.getText();
            double gpa = Double.parseDouble(gpaField.getText());

            Student student = new Student(
                id, name, age, department, gpa
            );

            JOptionPane.showMessageDialog(
                this,
                student.displayInfo(),
                "Student Information",
                JOptionPane.INFORMATION_MESSAGE
            );

        } catch (NumberFormatException ex) {

            JOptionPane.showMessageDialog(
                this,
                "Please enter valid numbers for ID, Age and GPA."
            );
        }
    }

    private void clearFields() {

        idField.setText("");
        nameField.setText("");
        ageField.setText("");
        departmentField.setText("");
        gpaField.setText("");
    }

    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> {
            new StudentUI().setVisible(true);
        });
    }
}
