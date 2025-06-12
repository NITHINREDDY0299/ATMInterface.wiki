import java.util.Scanner;
public class ATMInterface {
    private static final Scanner scanner = new Scanner(System.in);
    private static double balance = 1000.00; // Initial balance
    private static String pin = "1234"; // Default PIN

    public static void main(String[] args) {
        System.out.println("Welcome to the Java ATM Machine!");

        if (!authenticate()) {
            System.out.println("Authentication failed. Exiting.");
            return;
        }

        boolean exit = false;
        while (!exit) {
            displayMenu();
            int choice = getChoice();

            switch (choice) {
                case 1:
                    deposit();
                    break;
                case 2:
                    withdraw();
                    break;
                case 3:
                    checkBalance();
                    break;
                case 4:
                    changePin();
                    break;
                case 5:
                    System.out.println("Thank you for using our ATM. Goodbye!");
                    exit = true;
                    break;
                default:
                    System.out.println("Invalid option. Please choose again.");
            }
        }
    }

    private static boolean authenticate() {
        System.out.print("Please enter your 4-digit PIN: ");
        String inputPin = scanner.nextLine().trim();

        int attempts = 1;
        while (!inputPin.equals(pin) && attempts < 3) {
            System.out.println("Incorrect PIN. Please try again.");
            System.out.print("Enter PIN: ");
            inputPin = scanner.nextLine().trim();
            attempts++;
        }

        if (inputPin.equals(pin)) {
            System.out.println("Authentication successful.\n");
            return true;
        } else {
            System.out.println("Too many incorrect attempts.");
            return false;
        }
    }

    private static void displayMenu() {
        System.out.println("\nATM Main Menu:");
        System.out.println("1. Deposit Amount");
        System.out.println("2. Withdraw Amount");
        System.out.println("3. Check Balance");
        System.out.println("4. Change PIN");
        System.out.println("5. Exit");
        System.out.print("Select an option (1-5): ");
    }

    private static int getChoice() {
        String input = scanner.nextLine().trim();
        try {
            int choice = Integer.parseInt(input);
            return choice;
        } catch (NumberFormatException e) {
            return -1;
        }
    }

    private static void deposit() {
        System.out.print("Enter amount to deposit: ");
        String input = scanner.nextLine().trim();

        try {
            double amount = Double.parseDouble(input);
            if (amount <= 0) {
                System.out.println("Amount must be positive.");
                return;
            }
            balance += amount;
            System.out.printf("Successfully deposited $%.2f", amount);
        } catch (NumberFormatException e) {
            System.out.println("Invalid amount entered.");
        }
    }

    private static void withdraw() {
        System.out.print("Enter amount to withdraw: ");
        String input = scanner.nextLine().trim();

        try {
            double amount = Double.parseDouble(input);
            if (amount <= 0) {
                System.out.println("Amount must be positive.");
                return;
            }
            if (amount > balance) {
                System.out.println("Insufficient balance for this withdrawal.");
                return;
            }
            balance -= amount;
            System.out.printf("Successfully withdrew $%.2f", amount);
        } catch (NumberFormatException e) {
            System.out.println("Invalid amount entered.");
        }
    }

    private static void checkBalance() {
        System.out.printf("Your current balance is: $%.2f%n", balance);
    }

    private static void changePin() {
        System.out.print("Enter current PIN: ");
        String currentPin = scanner.nextLine().trim();

        if (!currentPin.equals(pin)) {
            System.out.println("Incorrect current PIN. PIN change aborted.");
            return;
        }

        System.out.print("Enter new 4-digit PIN: ");
        String newPin = scanner.nextLine().trim();

        if (!isValidPin(newPin)) {
            System.out.println("Invalid PIN format. PIN must be 4 digits.");
            return;
        }

        System.out.print("Confirm new PIN: ");
        String confirmPin = scanner.nextLine().trim();

        if (!newPin.equals(confirmPin)) {
            System.out.println("PIN confirmation does not match. PIN change aborted.");
            return;
        }

        pin = newPin;
        System.out.println("PIN successfully changed.");
    }

    private static boolean isValidPin(String input) {
        if (input.length() != 4) return false;
        for (char c : input.toCharArray()) {
            if (!Character.isDigit(c)) return false;
        }
        return true;
    }
}

