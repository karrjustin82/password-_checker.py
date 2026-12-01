password = "python123"
user = input("Enter password: ")

while user != password:
    user = input("Enter password: ")

else:
    print("Access granted")