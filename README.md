from collections import deque

books = {}
book_ids = set()
requests = deque()

while True:
    print("\n===== LIBRARY MANAGEMENT =====")
    print("1. Add Book")
    print("2. Search Book")
    print("3. Show All Books")
    print("4. Borrow Book")
    print("5. Process Borrow Request")
    print("6. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        book_id = input("Enter Book ID: ")

        if book_id in book_ids:
            print("Book ID already exists!")
        else:
            title = input("Enter Book Name: ")
            author = input("Enter Author Name: ")

            books[book_id] = {
                "title": title,
                "author": author
            }

            book_ids.add(book_id)
            print("Book Added Successfully!")

    elif choice == "2":
        book_id = input("Enter Book ID: ")

        if book_id in books:
            print("Book Name:", books[book_id]["title"])
            print("Author:", books[book_id]["author"])
        else:
            print("Book Not Found!")

    elif choice == "3":
        for book_id, details in books.items():
            print(book_id, details)

    elif choice == "4":
        book_id = input("Enter Book ID: ")

        if book_id in books:
            requests.append(book_id)
            print("Borrow Request Added!")
        else:
            print("Book Not Found!")

    elif choice == "5":
        if requests:
            print("Processed Book:", requests.popleft())
        else:
            print("No Pending Requests!")

    elif choice == "6":
        print("Thank You!")
        break

    else:
        print("Invalid Choice!")
