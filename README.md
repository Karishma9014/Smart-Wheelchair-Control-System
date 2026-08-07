# Smart-Wheelchair-Control-System
Description:-
Smart Wheelchair Control System is designed to assist elderly and physically challenged people in moving safely. The wheelchair can move in different directions based on user commands and can stop automatically when an obstacle is detected using sensors.
code:-
#include <stdio.h>

int main() {
    int choice;

    printf("Smart Wheelchair Control\n");
    printf("1. Move Forward\n");
    printf("2. Move Backward\n");
    printf("3. Turn Left\n");
    printf("4. Turn Right\n");
    printf("5. Stop\n");

    printf("Enter your choice: ");
    scanf("%d", &choice);

    switch(choice) {
        case 1:
            printf("Wheelchair Moving Forward...\n");
            break;
        case 2:
            printf("Wheelchair Moving Backward...\n");
            break;
        case 3:
            printf("Wheelchair Turning Left...\n");
            break;
        case 4:
            printf("Wheelchair Turning Right...\n");
            break;
        case 5:
            printf("Wheelchair Stopped.\n");
            break;
        default:
            printf("Invalid Choice!\n");
    }

    return 0;
}
sample input:-Enter your choice: 1
sample output:-Wheelchair Moving Forward...

Features:-
Move forward, backward, left, and right.
Stop the wheelchair using a command.
Can be integrated with obstacle detection sensors.
Can support Bluetooth, voice, or joystick control.
