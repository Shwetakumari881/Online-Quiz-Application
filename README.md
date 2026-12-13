# Online-Quiz-Application
Ask simple questions and calculate the user's score.

import java.util.Scanner;

public class Quiz {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int score = 0;
        String answer;

        System.out.println("WELCOME TO JAVA QUIZ");

        System.out.println("\n1. Which language is used for web pages?");
        System.out.println("a) HTML  b) C  c) Java");
        answer = sc.next();
        if (answer.equalsIgnoreCase("a")) score++;

        System.out.println("\n2. Which is a programming language?");
        System.out.println("a) CSS  b) Python  c) HTML");
        answer = sc.next();
        if (answer.equalsIgnoreCase("b")) score++;

        System.out.println("\n3. Which symbol ends a Java statement?");
        System.out.println("a) .  b) ,  c) ;");
        answer = sc.next();
        if (answer.equals("c")) score++;

        System.out.println("\nYour Score: " + score + "/3");

        if (score == 3)
            System.out.println("Excellent!");
        else
            System.out.println("Keep Practising!");

        sc.close();
    }
}
