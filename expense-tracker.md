# Expense Tracker – Daily Budget ₹500

## Python Code

```python
budget = 500
total_spent = 0
expense_count = 0

while True:
    expense = int(input("Enter expense amount (0 to stop): "))

    if expense == 0:
        break

    elif expense < 0:
        print("Enter a positive amount")

    else:
        total_spent += expense
        expense_count += 1

        if total_spent < budget:
            print("₹", budget - total_spent, "left")

        elif total_spent == budget:
            print("Budget reached.")

        else:
            print("₹", total_spent - budget, "over budget")

print("\nNumber of valid expenses:", expense_count)
print("Total spent: ₹", total_spent)
```

## Test Output

```text
Enter expense amount (0 to stop): 200
₹ 300 left
Enter expense amount (0 to stop): -10
Enter a positive amount
Enter expense amount (0 to stop): 300
Budget reached.
Enter expense amount (0 to stop): 50
₹ 50 over budget
Enter expense amount (0 to stop): 0

Number of valid expenses: 3
Total spent: ₹ 550
```

## Conclusion

The program tracks daily expenses against a ₹500 budget using while loop and if/elif/else statements. It rejects negative expenses and displays the final expense summary.
