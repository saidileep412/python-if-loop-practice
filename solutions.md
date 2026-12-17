# Python If and Loop Practice

## Exercise 1 – Even or Odd

```python
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

## Exercise 2 –passing scores
```python

count = 0

for i in range(1,6):
    score =int(input("enter your score:"))
    if score >= 40:
        count=count +1
print("passed:",count)

```

## Exercise 3 – Multiples of 3

```python
n = int(input("enter a number:"))
total = 0
for i in range (1,n+1):
    if i % 3 == 0:
        total = total +i
print("Total:",total)

```

## Exercise 4 – Fill a Piggy Bank

```python
balance = 0

while balance < 100:
    deposit = int(input("Enter deposit amount: "))

    if deposit <= 0:
        print("Enter a positive amount")
    else:
        balance = balance + deposit

        if balance < 100:
            print("Amount left to save:", 100 - balance)

print("Congratulations! You saved ₹100 or more.")
```
