# Strings and Methods Assignment
# Author: [Your Name]
# This program demonstrates the use of Python's built-in string methods
# such as upper(), lower(), split(), replace(), and find().

def string_operations():
    try:
        # Read string input from user
        text = input("Enter a string: ")

        # Convert to uppercase
        print("\nUppercase:", text.upper())

        # Convert to lowercase
        print("Lowercase:", text.lower())

        # Split string by spaces
        print("Split by spaces:", text.split(" "))

        # Replace a substring
        old = input("\nEnter substring to replace: ")
        new = input("Enter new substring: ")
        print("After replacement:", text.replace(old, new))

        # Find index of a substring
        sub = input("\nEnter substring to find: ")
        index = text.find(sub)
        if index != -1:
            print(f"Substring '{sub}' found at index:", index)
        else:
            print(f"Substring '{sub}' not found.")

    except Exception as e:
        print("Error occurred:", e)

# Run the program
if __name__ == "__main__":
    string_operations()
