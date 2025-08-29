# week-3-python
def calculate_discount(price, discount_percent):
    if discount_percent >= 20:
        discount_amount = price * (discount_percent / 100)
        return price - discount_amount
    else:
        return price

def main():
    try:
        original_price = float(input("Enter the original price of the item: "))
        discount_percent = float(input("Enter the discount percentage: "))
        final_price = calculate_discount(original_price, discount_percent)
        
        if discount_percent >= 20:
            print(f"After applying a {discount_percent}% discount, the final price is: {final_price:.2f}")
        else:
            print(f"No discount applied. The original price is: {original_price:.2f}")
    except ValueError:
        print("Please enter valid numerical values.")

if __name__ == "__main__":
    main()
