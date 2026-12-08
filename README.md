
# PHYSICS CALCULATOR
# Five Physics Operations Using Functions and While Loop

# Function 1: Speed
def calculate_speed():
    distance = float(input("Enter distance (m): "))
    time = float(input("Enter time (s): "))
    speed = distance / time
    print("Speed =", speed, "m/s")


# Function 2: Force
def calculate_force():
    mass = float(input("Enter mass (kg): "))
    acceleration = float(input("Enter acceleration (m/s²): "))
    force = mass * acceleration
    print("Force =", force, "N")


# Function 3: Work Done
def calculate_work():
    force = float(input("Enter force (N): "))
    distance = float(input("Enter distance (m): "))
    work = force * distance
    print("Work Done =", work, "J")


# Function 4: Power
def calculate_power():
    work = float(input("Enter work done (J): "))
    time = float(input("Enter time (s): "))
    power = work / time
    print("Power =", power, "W")


# Function 5: Density
def calculate_density():
    mass = float(input("Enter mass (kg): "))
    volume = float(input("Enter volume (m³): "))
    density = mass / volume
    print("Density =", density, "kg/m³")


# Main Program
while True:
    print("\n===== PHYSICS CALCULATOR =====")
    print("1. Calculate Speed")
    print("2. Calculate Force")
    print("3. Calculate Work Done")
    print("4. Calculate Power")
    print("5. Calculate Density")

    choice = input("Select an operation (1-5): ")

    if choice == "1":
        calculate_speed()
    elif choice == "2":
        calculate_force()
    elif choice == "3":
        calculate_work()
    elif choice == "4":
        calculate_power()
    elif choice == "5":
        calculate_density()
    else:
        print("Invalid choice!")

    # Ask user whether to continue
    answer = input("\nDo you want to continue? (yes/no): ")

    if answer.lower() != "yes":
        print("Thank you for using the Physics Calculator!")
        break
