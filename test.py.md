

print("( + = плюс),( - = минус),\n( ** = возведение в степень),\n( * = умножить),( / = разделить),\n( % = деление по модулю)\n")
g=str(input(" + , - , ** , * , / , %  : что выбираем? \n:"))

a=float(input("первое число:"))
b=float(input("второе число:"))

if g == "+":
    c = a + b
    print("Ответ: " + str(c))

elif g == "-":
    c = a - b
    print("Ответ: " + str(c))

elif g == "**":
    c = a ** b
    print("Ответ: " + str(c))

elif g == "%":
    c = a % b
    print("Ответ: " + str(c))

elif g == "*":
    c = a * b
    print("Ответ: " + str(c))

elif g == "/":
    c = a / b
    print("Ответ: " + str(c))

else:
    print("не верная операция!")
print()