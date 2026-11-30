# COS-202-Project-assignment-
student-manager-Java program 
// Name: AUSE TERDUE THOMAS
// Matric No: PAS/MTH/24/012
// Task: 9.1 - Final Mini Project
// Simple student record system using arrays and methods.

import java.util.Scanner;
public class StudentManager {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String[] names = new String[3];
        int[] scores = new int[3];
        for (int i = 0; i < 3; i++) {
            System.out.print("Enter name " + (i+1) + ": ");
            names[i] = sc.nextLine();
            System.out.print("Enter score: ");
            scores[i] = Integer.parseInt(sc.nextLine());
        }
        System.out.println("\n--- RESULTS ---");
        for (int i = 0; i < 3; i++) {
            System.out.println(names[i] + " - " + scores[i] + " - " + (scores[i] >= 40 ? "PASS" : "FAIL"));
        }
        sc.close();
    }
}