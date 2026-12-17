# Python Homework – Loops and Conditional Statements

## Exercise 1 – Count Positive, Negative and Zero Values

### Python Code

```python
positive = 0
negative = 0
zero = 0

for i in range(6):
    num = int(input("Enter a number: "))

    if num > 0:
        positive += 1

    elif num < 0:
        negative += 1

    else:
        zero += 1

print("Positive numbers:", positive)
print("Negative numbers:", negative)
print("Zero numbers:", zero)
```

### Sample Output

```text
Enter a number: 3
Enter a number: -1
Enter a number: 0
Enter a number: 5
Enter a number: -4
Enter a number: 0

Positive numbers: 2
Negative numbers: 2
Zero numbers: 2
```

## Exercise 2 – Calculate Shopping Total

### Python Code

```python
total = 0

while True:
    price = float(input("Enter item price (0 to finish): "))

    if price == 0:
        break

    elif price < 0:
        print("Warning: Enter a positive price")

    else:
        total += price

discount = 0

if total >= 1000:
    discount = total * 0.10

final_total = total - discount

print("Subtotal: ₹", total)
print("Discount: ₹", discount)
print("Final total: ₹", final_total)
```

### Sample Output – Test 1 (Below ₹1,000)

```text
Enter item price (0 to finish): 400
Enter item price (0 to finish): 300
Enter item price (0 to finish): 0

Subtotal: ₹ 700.0
Discount: ₹ 0
Final total: ₹ 700.0
```

### Sample Output – Test 2 (Exactly ₹1,000)

```text
Enter item price (0 to finish): 600
Enter item price (0 to finish): 400
Enter item price (0 to finish): 0

Subtotal: ₹ 1000.0
Discount: ₹ 100.0
Final total: ₹ 900.0
```

## Conclusion

Both programs successfully demonstrate Python looping statements and conditional statements.

The first program counts positive, negative and zero values using a for loop.

The second program calculates shopping expenses using a while loop and applies a 10% discount when the subtotal is ₹1,000 or more.
