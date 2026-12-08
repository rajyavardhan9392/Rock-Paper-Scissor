# Rock-Paper-Scissor
Online rock paper scissor game, very interesting to play with computer.
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
    int user_choice, user_score = 0, cmp_score = 0;
    int cmp_choice;
    char check;

    srand(time(NULL));   // Seed only once

    do
    {
        printf("\nWelcome to Rock-Paper-Scissors!\n");
        printf("1. Rock\n2. Paper\n3. Scissor\n");
        printf("Enter your choice: ");
        scanf("%d", &user_choice);

        if(user_choice < 1 || user_choice > 3)
        {
            printf("Invalid choice!\n");
            continue;
        }

        cmp_choice = (rand() % 3) + 1;

        printf("Computer chose: ");
        if(cmp_choice == 1)
            printf("Rock\n");
        else if(cmp_choice == 2)
            printf("Paper\n");
        else
            printf("Scissor\n");

        if(user_choice == cmp_choice)
        {
            printf("It's a draw!\n");
        }
        else if((user_choice == 1 && cmp_choice == 3) ||
                (user_choice == 2 && cmp_choice == 1) ||
                (user_choice == 3 && cmp_choice == 2))
        {
            printf("You win this round!\n");
            user_score++;
        }
        else
        {
            printf("Computer wins this round!\n");
            cmp_score++;
        }

        printf("Play again? (y/n): ");
        scanf(" %c", &check);

    } while(check == 'y' || check == 'Y');

    printf("\nFinal Score:\n");
    printf("You: %d\n", user_score);
    printf("Computer: %d\n", cmp_score);

    if(user_score > cmp_score)
        printf("Congratulations! You won the game.\n");
    else if(cmp_score > user_score)
        printf("You lost the game.\n");
    else
        printf("The game is a draw.\n");

    return 0;
}
