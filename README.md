import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("energy_data.json")


def load_data():
    if not DATA_FILE.exists():
        return {"records": [], "budget": 0.0}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if not isinstance(data, dict):
            raise ValueError("Invalid data format")

        records = data.get("records", [])
        budget = data.get("budget", 0.0)

        if not isinstance(records, list):
            records = []
        if not isinstance(budget, (int, float)) or budget < 0:
            budget = 0.0

        return {"records": records, "budget": float(budget)}
    except (json.JSONDecodeError, OSError, ValueError):
        print("Warning: Could not read saved data. Starting with an empty file.")
        return {"records": [], "budget": 0.0}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def get_amount(prompt):
    while True:
        try:
            value = float(input(prompt))
            if value < 0:
                print("Amount cannot be negative.")
                continue
            return value
        except ValueError:
            print("Please enter a valid number.")


def set_budget(data):
    data["budget"] = get_amount("Enter monthly energy budget: ")
    save_data(data)
    print("Monthly budget updated.")


def add_record(data):
    record = {
        "id": max(
            (item.get("id", 0) for item in data["records"]
             if isinstance(item, dict) and isinstance(item.get("id"), int)),
            default=0
        ) + 1,
        "date": datetime.now().strftime("%Y-%m-%d"),
        "type": input("Energy type (electricity/gas/other): ").strip().lower(),
        "consumption": get_amount("Consumption units: "),
        "cost": get_amount("Total cost: ")
    }

    if not record["type"]:
        print("Energy type cannot be empty.")
        return

    data["records"].append(record)
    save_data(data)
    print("Energy record saved.")


def show_records(data):
    if not data["records"]:
        print("No energy records available.")
        return

    print("\nENERGY RECORDS")
    for record in data["records"]:
        if isinstance(record, dict):
            print(
                f"ID: {record.get('id', 'N/A')} | "
                f"Date: {record.get('date', 'N/A')} | "
                f"Type: {record.get('type', 'N/A')} | "
                f"Usage: {record.get('consumption', 0)} | "
                f"Cost: ${record.get('cost', 0):.2f}"
            )


def show_summary(data):
    valid_records = [
        item for item in data["records"]
        if isinstance(item, dict)
    ]

    total_cost = sum(
        item.get("cost", 0) for item in valid_records
        if isinstance(item.get("cost", 0), (int, float))
    )

    total_usage = sum(
        item.get("consumption", 0) for item in valid_records
        if isinstance(item.get("consumption", 0), (int, float))
    )

    print("\nMONTHLY ENERGY SUMMARY")
    print(f"Total recorded usage: {total_usage:.2f} units")
    print(f"Total recorded cost: ${total_cost:.2f}")
    print(f"Monthly budget: ${data['budget']:.2f}")

    if data["budget"] > 0:
        remaining = data["budget"] - total_cost
        print(f"Remaining budget: ${remaining:.2f}")

        if remaining < 0:
            print("Warning: Your recorded expenses exceed the budget.")
        else:
            print("Your recorded expenses are within budget.")


def main():
    data = load_data()

    while True:
        print("\nHOME ENERGY BUDGET PLANNER")
        print("1. Set monthly budget")
        print("2. Add energy record")
        print("3. View records")
        print("4. View summary")
        print("5. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            set_budget(data)
        elif choice == "2":
            add_record(data)
        elif choice == "3":
            show_records(data)
        elif choice == "4":
            show_summary(data)
        elif choice == "5":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
