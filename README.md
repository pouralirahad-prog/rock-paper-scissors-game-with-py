# rock-paper-scissors-game-with-py

import random
wins_user = 0
wins_comp = 0
options = ['rock', 'paper', 'scissors']

while True:
    choice = input("Enter (rock/paper/scissors/show/wq): ").lower()

    if choice == "show":
        print(f"You: {wins_user} Computer: {wins_comp}")
        continue
    if choice == "wq":
        print("Game ended.")
        break

    if choice not in options:
        print("Invalid input!")
        continue

    comp = random.choice(options)
    print("Computer:", comp)


    if choice == comp:
        print("Draw!")


    elif (choice == "rock" and comp == "paper") or \
        (choice == "paper" and comp == "scissors") or \
        (choice == "scissors" and comp == "rock"):
        print("Computer wins!")
        wins_comp += 1


    else:
        print("You win!")
wins_user += 1
