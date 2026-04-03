# sandiphackweb
all hack link provide
THIS LINK IS AUTOMATED SYSTEM(AUTOMATIC OPEN AND CLOSED DOOR)
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define PASSWORD "@SANDIP9013"
#define MAX_ATTEMPTS 1

// Function declarations
void openDoor();
void closeDoor();
void delaySeconds(int seconds);
int detectPerson();
int verifyPassword();
void alarmSystem();
void displayMenu();
void showHeader();

int main() {
    int choice;

    while(1) {
        system("cls"); // Use "clear" for Linux
        showHeader();
        displayMenu();

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch(choice) {

            case 1:
                system("cls");
                showHeader();
                printf("\n[ AUTOMATIC MODE ]\n");
                if(detectPerson()) {
                    printf("\nSTATUS : PERSON DETECTED\n");

                    if(verifyPassword()) {
                        openDoor();
                        delaySeconds(3);
                        closeDoor();
                    } else {
                        alarmSystem();
                    }
                } else {
                    printf("\nSTATUS : NO PERSON DETECTED\n");
                }
                break;

            case 2:
                system("cls");
                showHeader();
                printf("\n[ MANUAL OPEN MODE ]\n");
                openDoor();
                break;

            case 3:
                system("cls");
                showHeader();
                printf("\n[ MANUAL CLOSE MODE ]\n");
                closeDoor();
                break;

            case 4:
                printf("\nSYSTEM SHUTTING DOWN...\n");
                exit(0);

            default:
                printf("\nINVALID CHOICE!\n");
        }

        printf("\nPress Enter to continue...");
        getchar();
        getchar();
    }

    return 0;
}

// Header display
void showHeader() {
    printf("=========================================\n");
    printf("     AUTOMATIC DOOR CONTROL SYSTEM\n");
    printf("=========================================\n");
}

// Menu display
void displayMenu() {
    printf("\n----------- MENU -----------\n");
    printf("1. Automatic Mode\n");
    printf("2. Manual Open Door\n");
    printf("3. Manual Close Door\n");
    printf("1. Emergency mode\n");
    printf("4. Exit\n");
    printf("-----------------------------\n");
}

// Sensor simulation
int detectPerson() {
    int sensor;
    printf("\nSensor (1 = Detected, 0 = Not Detected): ");
    scanf("%d", &sensor);
    return sensor;
}

// Password verification
int verifyPassword() {
    char input[20];
    int attempts = 0;

    while(attempts < MAX_ATTEMPTS) {
        printf("Enter Password: ");
        scanf("%s", input);

        if(strcmp(input, PASSWORD) == 0) {
            printf("ACCESS : GRANTED\n");
            return 1;
        } else {
            printf("ACCESS : DENIED (%d/%d)\n", attempts+1, MAX_ATTEMPTS);
            attempts++;
        }
    }
    return 0;
}

// Door opening with progress bar
void openDoor() {
    printf("\n[ DOOR OPENING ]\n");

    for(int i = 0; i <= 100; i += 20) {
        printf("[");
        for(int j = 0; j < i/10; j++) printf("#");
        for(int j = i/10; j < 10; j++) printf(" ");
        printf("] %d%%\n", i);

        delaySeconds(1);
    }

    printf("STATUS : DOOR FULLY OPEN \n");
}

// Door closing with progress bar
void closeDoor() {
    printf("\n[ DOOR CLOSING ]\n");

    for(int i = 100; i >= 0; i -= 20) {
        printf("[");
        for(int j = 0; j < i/10; j++) printf("#");
        for(int j = i/10; j < 10; j++) printf(" ");
        printf("] %d%%\n", i);

        delaySeconds(1);
    }

    printf("STATUS : DOOR FULLY CLOSED \n");
}

// Alarm system
void alarmSystem() {
    printf("\n!!! SECURITY ALERT !!! \n");

    for(int i = 0; i < 5; i++) {
        printf("ALARM SOUNDING...\n");
        delaySeconds(1);
    }
}

// Delay function
void delaySeconds(int seconds) {
    time_t start = time(NULL);
    while(time(NULL) - start < seconds);
  
 }

// Emergency system
void emergency(){
     printf("\n!!! EMERGENCY ALERT !!! \n");

     for(int i = 0; i < 5; i++);
        printf(" Emergency option...\n");
        delaySeconds(1);
}

