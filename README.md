# Smart_Payment-_Processing-System-_Mohd-Anis_202501100700094__section-B

                                    #    NAME:MOHD ANIS
                                    #    ROLL NO:202501100700094
                                    #    BRANCH:ECE(B)

                                    #    PROBLEM STATEMENT: Smart Payment Processing System



from abc import ABC, abstractmethod

# Abstract Base Class
class Payment(ABC):
    def __init__(self, user_name):
        self.user_name = user_name
        self.original_amount = 0
        self.final_amount = 0

    @abstractmethod
    def pay(self, amount):
        pass

    def generate_receipt(self):
        print("\n----- Payment Receipt -----")
        print(f"User: {self.user_name}")
        print(f"Original Amount: ₹{self.original_amount:.2f}")
        print(f"Final Amount Paid: ₹{self.final_amount:.2f}")
        print("---------------------------\n")


# Credit Card Payment
class CreditCardPayment(Payment):
    def pay(self, amount):
        self.original_amount = amount
        gateway_fee = 0.02 * amount
        gst = 0.18 * gateway_fee
        self.final_amount = amount + gateway_fee + gst

        print("Processing Credit Card Payment...")
        self.generate_receipt()


# UPI Payment
class UPIPayment(Payment):
    def pay(self, amount):
        self.original_amount = amount
        cashback = 50 if amount > 1000 else 0
        self.final_amount = amount - cashback

        print("Processing UPI Payment...")
        print(f"Cashback Applied: ₹{cashback}")
        self.generate_receipt()


# PayPal Payment
class PayPalPayment(Payment):
    def pay(self, amount):
        self.original_amount = amount
        international_fee = 0.03 * amount
        conversion_fee = 20
        self.final_amount = amount + international_fee + conversion_fee

        print("Processing PayPal Payment...")
        self.generate_receipt()


# Wallet Payment
class WalletPayment(Payment):
    def __init__(self, user_name, balance):
        super().__init__(user_name)
        self.balance = balance

    def pay(self, amount):
        self.original_amount = amount
        print("Processing Wallet Payment...")

        if amount > self.balance:
            print("Transaction Failed: Insufficient Balance!")
            print(f"Available Balance: ₹{self.balance:.2f}\n")
            return

        self.balance -= amount
        self.final_amount = amount

        print(f"Remaining Wallet Balance: ₹{self.balance:.2f}")
        self.generate_receipt()


# Polymorphic Function
def process_payment(payment, amount):
    payment.pay(amount)


# -------------------------------
# User Input Section
# -------------------------------
if __name__ == "__main__":
    print("Select Payment Method:")
    print("1. Credit Card")
    print("2. UPI")
    print("3. PayPal")
    print("4. Wallet")

    choice = int(input("Enter your choice (1-4): "))
    name = input("Enter your name: ")
    amount = float(input("Enter amount: ₹"))

    if choice == 1:
        payment = CreditCardPayment(name)

    elif choice == 2:
        payment = UPIPayment(name)

    elif choice == 3:
        payment = PayPalPayment(name)

    elif choice == 4:
        balance = float(input("Enter wallet balance: ₹"))
        payment = WalletPayment(name, balance)

    else:
        print("Invalid choice!")
        exit()

    process_payment(payment, amount)
