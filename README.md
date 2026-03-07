    ## Project Link

[Click here to open the project](https://your-link-here.com)
import os

FILE_NAME = "tasks.txt"

def load_tasks():
    tasks = []
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            for line in f:
                name, priority, status = line.strip().split("|")
                tasks.append({
                    "name": name,
                    "priority": priority,
                    "done": status == "done"
                })
    return tasks

def save_tasks(tasks):
    with open(FILE_NAME, "w", encoding="utf-8") as f:
        for task in tasks:
            status = "done" if task["done"] else "todo"
            f.write(f'{task["name"]}|{task["priority"]}|{status}\n')

def add_task(tasks):
    name = input("Smiya dyal lmohima: ")
    priority = input("Priorité (Low / Medium / High): ")
    tasks.append({
        "name": name,
        "priority": priority,
        "done": False
    })
    print("✅ Tzad lmohima b nja7")

def show_tasks(tasks):
    if not tasks:
        print("📭 Ma kayn ta mohima")
        return

    print("\n--- List dyal lmohimat ---")
    for i, task in enumerate(tasks, 1):
        status = "✔" if task["done"] else "✘"
        print(f"{i}. {task['name']} | {task['priority']} | {status}")

def complete_task(tasks):
    show_tasks(tasks)
    try:
        num = int(input("Rqm lmohima li tsalat: "))
        tasks[num - 1]["done"] = True
        print("🎉 Tsalat lmohima")
    except:
        print("❌ Ikhtiyar ghalat")

def delete_task(tasks):
    show_tasks(tasks)
    try:
        num = int(input("Rqm lmohima li t7ayd: "))
        tasks.pop(num - 1)
        print("🗑 Tt7ayat lmohima")
    except:
        print("❌ Ikhtiyar ghalat")

def menu():
    print("""
=== Time Manager ===
1. Zid mohima
2. Wer lmohimat
3. 3alem mohima kamkmla
4. 7ayd mohima
5. Khroj
""")

def main():
    tasks = load_tasks()

    while True:
        menu()
        choice = input("Ikhtar: ")

        if choice == "1":
            add_task(tasks)
        elif choice == "2":
            show_tasks(tasks)
        elif choice == "3":
            complete_task(tasks)
        elif choice == "4":
            delete_task(tasks)
        elif choice == "5":
            save_tasks(tasks)
            print("👋 Bslama")
            break
        else:
            print("❌ Ikhtiyar ghalat")

if __name__ == "__main__":
    main()
