#include <iostream>
using namespace std;

int main() {
    char answer;
    int score = 0;

    cout << "=============================\n";
    cout << "      WELCOME TO QUIZ GAME   \n";
    cout << "=============================\n\n";

    // Question 1
    cout << "Q1. What is the capital of France?\n";
    cout << "A. Berlin\nB. Madrid\nC. Paris\nD. Rome\n";
    cout << "Enter your answer (A/B/C/D): ";
    cin >> answer;

    if (toupper(answer) == 'C') {
        cout << "Correct!\n\n";
        score++;
    } else {
        cout << "Wrong! Correct answer is C. Paris\n\n";
    }

    // Question 2
    cout << "Q2. Which planet is known as the Red Planet?\n";
    cout << "A. Earth\nB. Mars\nC. Jupiter\nD. Venus\n";
    cout << "Enter your answer (A/B/C/D): ";
    cin >> answer;

    if (toupper(answer) == 'B') {
        cout << "Correct!\n\n";
        score++;
    } else {
        cout << "Wrong! Correct answer is B. Mars\n\n";
    }

    // Question 3
    cout << "Q3. What is 5 + 3?\n";
    cout << "A. 6\nB. 7\nC. 8\nD. 9\n";
    cout << "Enter your answer (A/B/C/D): ";
    cin >> answer;

    if (toupper(answer) == 'C') {
        cout << "Correct!\n\n";
        score++;
    } else {
        cout << "Wrong! Correct answer is C. 8\n\n";
    }

    // Final Score
    cout << "=============================\n";
    cout << "         QUIZ FINISHED       \n";
    cout << "=============================\n";
    cout << "Your Final Score: " << score << " / 3\n";

    if (score == 3) {
        cout << "Excellent Performance!\n";
    } else if (score == 2) {
        cout << "Good Job!\n";
    } else {
        cout << "Better Luck Next Time!\n";
    }

    return 0;
}
