# Password-Gen
import random
import string

print("🔐 Strong Password Generator")

length = int(input("Enter password length (e.g. 12): "))

# Characters to use
letters = string.ascii_letters
digits = string.digits
symbols = string.punctuation

all_chars = letters + digits + symbols

password = "".join(random.choice(all_chars) for _ in range(length))

print("Your strong password is:")
print(password)
