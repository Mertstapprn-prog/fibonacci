import java.util.Scanner;
public class Lab4Example {
    public static int fibonacci(int n) {
        //1 1 2 3 5 8 13 21
        if (n == 1 || n == 2) {
            return 1;
        }
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    public static void main(String[] args) {
        System.out.println("Enter the number of fibonacci series: ");
        Scanner scanner = new Scanner(System.in);
        int input = scanner.nextInt();
        System.out.println(fibonacci(input));
    }
}
