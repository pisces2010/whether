temp = float(input("Enter temperature in Celsius: "))
if temp < 0:
    print("It's too cold")

elif temp <=15:
    print("It's cold ,have to wear jacket ans heavy clothes")
elif temp<=26:
    print("it's moderate and warm enough to wear light clothes")

else:
    print("It's too hot, wear light clothes and stay hydrated")       
