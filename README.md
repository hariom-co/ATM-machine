import random
import qrcode

# Dummy User Data
balance = 15000
pin = "1234"

print("=== SWAGAT HAI PYTHON ATM MEIN ===")
entered_pin = input("Apna 4-digit PIN daalein (1234): ")

if entered_pin == pin:
    while True:
        print("\n--- Kripya Ek Option Chunein ---")
        print("1. Balance Check Karein")
        print("2. Cash Nikalein (Withdrawal)")
        print("3. Cash Jama Karein (Deposit)")
        print("4. QR Code se Cash Nikalein (UPI QR)")
        print("5. Exit")

        choice = input("Apna option number daalein (1-5): ")

        if choice == "1":
            print(f"\nAapka current balance hai: ₹{balance}")

        elif choice == "2":
            amount = int(input("Kitne paise nikalne hain?: ₹"))
            if amount <= balance:
                balance -= amount
                print(
                    f"₹{amount} nikal liye gaye hain. Bacha hua balance:"
                    f" ₹{balance}"
                )
            else:
                print("Insufficient balance! Aapke account mein itne paise nahi hain.")

        elif choice == "3":
            amount = int(input("Kitne paise jama karne hain?: ₹"))
            balance += amount
            print(f"₹{amount} jama ho gaye hain. Naya balance: ₹{balance}")

        elif choice == "4":
            amount = int(
                input("QR Code ke zariye kitna cash nikalna hai?: ₹")
            )
            if amount <= balance:
                # Ek unique transaction ID banate hain
                txn_id = random.randint(100000, 999999)
                # UPI payment link format (Scan karne par payment app khulega)
                qr_data = (
                    f"upi://pay?pa=atm@upi&pn=PythonATM&am={amount}&tn=Txn{txn_id}"
                )

                # QR Code generate karna
                qr = qrcode.QRCode(version=1, box_size=10, border=4)
                qr.add_data(qr_data)
                qr.make(fit=True)

                # Image banana aur save karna
                img = qr.make_image(fill_color="black", back_color="white")
                img.save("atm_qr.png")

                print("\nQR Code generate ho gaya hai! Photo khul rahi hai...")
                img.show()  # Yeh line QR code ko photo viewer mein open kar degi
            else:
                print("Insufficient balance!")

        elif choice == "5":
            print("ATM use karne ke liye dhanyavaad!")
            break
        else:
            print("Galat option! Kripya 1 se 5 ke beech chunein.")
else:
    print("Galat PIN! Access Denied.")
    
