# E-Commerce Product System
print("WELCOME TO ONLINE STORE")

products = [
    {"id":1,"name":"Laptop","price":50000},
    {"id":2,"name":"Mobile","price":20000},
    {"id":3,"name":"Headphones","price":3000},
]

cart = []

while True:

    print("\nProducts:")
    for p in products:
        print(p["id"], p["name"], "₹", p["price"])

    choice = input("Enter product ID (q to quit): ")

    if choice == "q":
        break

    for p in products:
        if str(p["id"]) == choice:
            cart.append(p)
            print(p["name"], "added to cart")

print("\nCart Items")

total = 0
for item in cart:
    print(item["name"], item["price"])
    total += item["price"]

print("Total:", total)
