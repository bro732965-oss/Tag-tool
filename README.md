BOLD = "\033[1m"
RED = "\033[91m"
GREEN = "\033[92m"
YELLOW = "\033[93m"
BLUE = "\033[94m"
MAGENTA = "\033[95m"
CYAN = "\033[96m"
WHITE = "\033[97m"
RESET = "\033[0m"

последнее = ""

while True:
    a = input("• ")

    if a == "<bold>":
        s = input("<text> ")
        последнее = BOLD + s + RESET
        print(последнее)

    elif a == "<up>":
        s = input("<text> ")
        последнее = s.upper()
        print(последнее)

    elif a == "<low>":
        s = input("<text> ")
        последнее = s.lower()
        print(последнее)

    elif a == "<cap>":
        s = input("<text> ")
        последнее = s.capitalize()
        print(последнее)

    elif a == "<trim>":
        s = input("<text> ")
        последнее = s.strip()
        print(последнее)

    elif a == "<len>":
        s = input("<text> ")
        последнее = str(len(s))
        print(последнее)

    elif a == "<rev>":
        s = input("<text> ")
        последнее = s[::-1]
        print(последнее)

    elif a == "<rep>":
        s = input("<text> ")
        o = input("<old> ")
        n = input("<new> ")
        последнее = s.replace(o, n)
        print(последнее)

    elif a == "<copy>":
        n = int(input("<N> "))
        s = input("<text> ")
        for i in range(n):
            print(s)
        последнее = s * n

    elif a == "<str>":
        d = int(input("<dots> "))
        s = input("<text> ")
        print("." * d)
        print(s)
        последнее = s

    elif a == "<red>":
        s = input("<text> ")
        последнее = RED + s + RESET
        print(последнее)

    elif a == "<green>":
        s = input("<text> ")
        последнее = GREEN + s + RESET
        print(последнее)

    elif a == "<blue>":
        s = input("<text> ")
        последнее = BLUE + s + RESET
        print(последнее)

    elif a == "<yellow>":
        s = input("<text> ")
        последнее = YELLOW + s + RESET
        print(последнее)

    elif a == "<magenta>":
        s = input("<text> ")
        последнее = MAGENTA + s + RESET
        print(последнее)

    elif a == "<cyan>":
        s = input("<text> ")
        последнее = CYAN + s + RESET
        print(последнее)

    elif a == "<white>":
        s = input("<text> ")
        последнее = WHITE + s + RESET
        print(последнее)

    elif a == "<text>":
        s = input("")
        последнее = s
        print(s)

    elif a == "<save>":
        if последнее == "":
            print("[ERROR] nothing to save")
        else:
            with open("saved.txt", "a", encoding="utf-8") as f:
                f.write(последнее + "\n")
            print("[SAVED]")

    else:
        print("[ERROR] unknown command")