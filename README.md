#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//   DONOR STRUCT 
struct Donor {
    char name[50];
    char blood_group[5];
    char location[50];
    char mobile[15];
    char address[100];
    int available;
    struct Donor* next;
};

struct Donor* head = NULL;

//  QUEUE STRUCT 
struct Request {
    char blood_group[5];
    char location[50];
    int priority;
};

struct Request queue[100];
int front = -1, rear = -1;

//  ADD DONOR 
void addDonor() {
    struct Donor* newDonor = (struct Donor*)malloc(sizeof(struct Donor));

    printf("Enter Name: ");
    scanf(" %[^\n]", newDonor->name);

    printf("Enter Blood Group: ");
    scanf("%s", newDonor->blood_group);

    printf("Enter Location: ");
    scanf(" %[^\n]", newDonor->location);

    printf("Enter Mobile: ");
    scanf("%s", newDonor->mobile);

    printf("Enter Address: ");
    scanf(" %[^\n]", newDonor->address);

    printf("Available (1-Yes, 0-No): ");
    scanf("%d", &newDonor->available);

    newDonor->next = head;
    head = newDonor;

    printf("Donor Added Successfully!\n");
}

// VIEW DONORS 
void viewDonors() {
    struct Donor* temp = head;

    if(temp == NULL) {
        printf("No Donors Available!\n");
        return;
    }

    while(temp != NULL) {
        printf("\nName: %s", temp->name);
        printf("\nBlood Group: %s", temp->blood_group);
        printf("\nLocation: %s", temp->location);
        printf("\nMobile: %s", temp->mobile);
        printf("\nAddress: %s", temp->address);
        printf("\nAvailable: %s\n",
               temp->available ? "Yes" : "No");
        printf("---------------------------\n");

        temp = temp->next;
    }
}

// SEARCH DONOR 
void searchDonor() {
    char bg[5];
    printf("Enter Blood Group: ");
    scanf("%s", bg);

    struct Donor* temp = head;
    int found = 0;

    while(temp != NULL) {
        if(strcmp(temp->blood_group, bg) == 0 && temp->available == 1) {
            printf("\nName: %s", temp->name);
            printf("\nLocation: %s", temp->location);
            printf("\nMobile: %s\n", temp->mobile);
            printf("----------------------\n");
            found = 1;
        }
        temp = temp->next;
    }

    if(!found)
        printf("No Matching Donors Found!\n");
}

//  ADD REQUEST 
void addRequest() {
    if(rear == 99) {
        printf("Queue Full!\n");
        return;
    }

    if(front == -1) front = 0;

    rear++;

    printf("Enter Blood Group Needed: ");
    scanf("%s", queue[rear].blood_group);

    printf("Enter Location: ");
    scanf(" %[^\n]", queue[rear].location);

    printf("Priority (1-Normal, 2-Urgent): ");
    scanf("%d", &queue[rear].priority);

    printf("Request Added!\n");
}

// PROCESS REQUEST 
void processRequest() {
    if(front == -1 || front > rear) {
        printf("No Requests Available!\n");
        return;
    }

    struct Request req = queue[front];
    front++;

    printf("\nProcessing Request for %s\n", req.blood_group);

    struct Donor* temp = head;
    int found = 0;

    while(temp != NULL) {
        if(strcmp(temp->blood_group, req.blood_group) == 0 && temp->available == 1) {
            printf("\nMatched Donor:");
            printf("\nName: %s", temp->name);
            printf("\nLocation: %s", temp->location);
            printf("\nMobile: %s\n", temp->mobile);
            printf("----------------------\n");
            found = 1;
            break;
        }
        temp = temp->next;
    }

    if(!found)
        printf("No Donor Available!\n");
}

// MAIN 
int main() {
    int choice;
    while(1) {
        printf("\n==== BLOOD MATCHING SYSTEM ====\n");
        printf("1. Add Donor\n");
        printf("2. View Donors\n");
        printf("3. Search Donor\n");
        printf("4. Add Request\n");
        printf("5. Process Request\n");
        printf("6. Exit\n");

        printf("Enter Choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1: addDonor(); break;
            case 2: viewDonors(); break;
            case 3: searchDonor(); break;
            case 4: addRequest(); break;
            case 5: processRequest(); break;
            case 6: exit(0);
            default: printf("Invalid Choice!\n");
        }
    }
    return 0;
}
