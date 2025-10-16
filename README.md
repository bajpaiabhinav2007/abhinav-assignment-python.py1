[aassignment python.py](https://github.com/user-attachments/files/22951045/aassignment.python.py)


def show_menu():
    print("\n====== CALORIE TRACKER ======")
    print("1. Add food item")
    print("2. View all items")
    print("3. View total calories")
    print("4. Exit")
    print("=============================")

food_log = []

while True:
    show_menu()
    choice = input("Enter your choice (1-4): ")

    if choice == '1':
        food = input("Enter food name: ")
        try:
            calories = int(input("Enter calories: "))
            food_log.append((food, calories))
            print(f"{food} with {calories} calories added!")
        except ValueError:
            print("Please enter a valid number for calories.")

    elif choice == '2':
        if not food_log:
            print("No items added yet.")
        else:
            print("\nYour Food Log:")
            for i, (food, cal) in enumerate(food_log, start=1):
                print(f"{i}. {food} - {cal} calories")

    elif choice == '3':
        total = sum(cal for _, cal in food_log)
        print(f"\nTotal Calories Consumed Today: {total}")

    elif choice == '4':
        print("Thank you for using Calorie Tracker! Stay healthy 🌱")
        break

    else:
        print("Invalid choice! Please try again.")
