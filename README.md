# calculator.py

def get_number(prompt):
    """
    Prompts the user for a numeric input.
    Uses exception handling to ensure valid float input.
    """
    while True:
        try:
            value = float(input(prompt))
            return value
        except ValueError:
            print("❌ Invalid input. Please enter a valid numeric value.")


def get_operator():
    """
    Prompts the user to select a valid arithmetic operator.
    """
    valid_operators = ['+', '-', '*', '/']
    
    while True:
        operator = input("Enter operator (+, -, *, /): ").strip()
        if operator in valid_operators:
            return operator
        else:
            print("❌ Invalid operator. Please choose from +, -, *, /.")


def calculate(num1, operator, num2):
    """
    Performs the arithmetic operation and handles division by zero.
    """
    try:
        if operator == '+':
            return num1 + num2
        elif operator == '-':
            return num1 - num2
        elif operator == '*':
            return num1 * num2
        elif operator == '/':
            return num1 / num2
    except ZeroDivisionError:
        print("❌ Error: Division by zero is not allowed.")
        return None


def main():
    print("=" * 40)
    print("🧮 Welcome to the Command-Line Calculator")
    print("=" * 40)

    while True:
        # Get user inputs
        num1 = get_number("Enter first number: ")
        operator = get_operator()
        num2 = get_number("Enter second number: ")

        # Perform calculation
        result = calculate(num1, operator, num2)

        # Display result if valid
        if result is not None:
            print(f"\n✅ Expression: {num1} {operator} {num2}")
            print(f"📊 Result: {result}\n")

        # Ask user to continue or exit
        choice = input("Do you want to perform another calculation? (y/n): ").strip().lower()
        if choice != 'y':
            print("\n👋 Thank you for using the calculator. Goodbye!")
            break


if __name__ == "__main__":
    main()
