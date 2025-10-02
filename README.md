# C-Prog-1
Project 1: Number Guessing Game!

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    //NUMBER GUESSING GAME!
    srand(time(NULL));
    int random_number = (rand() % 100) + 1;
    
   // printf("Random number between 1 and 100: %d\n", random_number);
    int no_of_guesses = 0;
    int guessed;
   do{
    printf("Guess The number: ");
    scanf("%d", &guessed);
if(guessed>random_number){printf("Lower number please!\n");}
else if(random_number>guessed){printf("Higher Number please!\n");}
else{
    printf("Congrats!!//");
}
 no_of_guesses++;
}while(guessed!=random_number);


printf("You guessed the number in %d attempts", no_of_guesses);
    return 0;
}
