#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// ===== Structure for a Book =====
struct Book {
    char name[100];
    char author[50];
    char id[20];
    int avail;
    struct Book *next;
};

// ===== Global variables =====
struct Book *head = NULL;
FILE *filePtr;

// ===== Function declarations =====
void menu();
void addBook();
void showBooks();
void searchBook();
void deleteBook();
void sortBooks();
void searchByID();
void saveOut(char *msg);
void loadDefaultBooks();
int totalBooks();

// ===== Main function =====
int main() {
    filePtr = fopen("project_output.txt", "w");
    if (filePtr == NULL) {
        printf("Cannot open file!\n");
        return 1;
    }

    loadDefaultBooks();
    menu();

    fclose(filePtr);
    return 0;
}

// ===== Save output =====
void saveOut(char *msg) {
    printf("%s", msg);
    fprintf(filePtr, "%s", msg);
}

// ===== Load default books =====
void loadDefaultBooks() {
    struct Book *b;

    b = malloc(sizeof(struct Book));
    strcpy(b->name, "Math");
    strcpy(b->author, "ABC");
    strcpy(b->id, "123456789");
    b->avail = 1;
    b->next = head;
    head = b;

    b = malloc(sizeof(struct Book));
    strcpy(b->name, "English");
    strcpy(b->author, "XYZ");
    strcpy(b->id, "123");
    b->avail = 1;
    b->next = head;
    head = b;

    b = malloc(sizeof(struct Book));
    strcpy(b->name, "Art & Sketch");
    strcpy(b->author, "abc");
    strcpy(b->id, "2200");
    b->avail = 1;
    b->next = head;
    head = b;

    b = malloc(sizeof(struct Book));
    strcpy(b->name, "Accounting");
    strcpy(b->author, "PQR");
    strcpy(b->id, "2345678B");
    b->avail = 1;
    b->next = head;
    head = b;

    b = malloc(sizeof(struct Book));
    strcpy(b->name, "Programming C");
    strcpy(b->author, "STR");
    strcpy(b->id, "1011");
    b->avail = 1;
    b->next = head;
    head = b;

    saveOut("5 default books added!\n");
}

// ===== Menu =====
void menu() {
    int choice;

    do {
        saveOut("\n=== Book System ===\n");
        saveOut("1.Add\n2.View\n3.Search\n4.Delete\n5.Sort\n6.Search by ID\n7.Count\n8.Exit\nEnter choice: ");

        scanf("%d", &choice);
        getchar();

        if (choice == 1) addBook();
        else if (choice == 2) showBooks();
        else if (choice == 3) searchBook();
        else if (choice == 4) deleteBook();
        else if (choice == 5) sortBooks();
        else if (choice == 6) searchByID();
        else if (choice == 7) {
            char buf[100];
            sprintf(buf, "Total books: %d\n", totalBooks());
            saveOut(buf);
        }
        else if (choice == 8) saveOut("Bye!\n");
        else saveOut("Invalid!\n");

    } while (choice != 8);
}

// ===== Add Book =====
void addBook() {
    struct Book *b = malloc(sizeof(struct Book));

    printf("Name: ");
    fgets(b->name, 100, stdin);
    b->name[strcspn(b->name, "\n")] = 0;

    printf("Author: ");
    fgets(b->author, 50, stdin);
    b->author[strcspn(b->author, "\n")] = 0;

    printf("ID: ");
    fgets(b->id, 20, stdin);
    b->id[strcspn(b->id, "\n")] = 0;

    b->avail = 1;
    b->next = head;
    head = b;

    saveOut("Book added!\n");
}

// ===== Show Books =====
void showBooks() {
    struct Book *t = head;

    if (!t) {
        saveOut("No books!\n");
        return;
    }

    while (t) {
        printf("Name: %s | Author: %s | ID: %s | %s\n",
               t->name, t->author, t->id,
               t->avail ? "Available" : "Checked Out");
        t = t->next;
    }
}

// ===== Search =====
void searchBook() {
    char key[100];
    int found = 0;

    printf("Enter name/author: ");
    fgets(key, 100, stdin);
    key[strcspn(key, "\n")] = 0;

    struct Book *t = head;

    while (t) {
        if (strstr(t->name, key) || strstr(t->author, key)) {
            printf("Found: %s\n", t->name);
            found = 1;
        }
        t = t->next;
    }

    if (!found) saveOut("Not found!\n");
}

// ===== Delete =====
void deleteBook() {
    char key[20];

    printf("Enter ID: ");
    fgets(key, 20, stdin);
    key[strcspn(key, "\n")] = 0;

    struct Book *t = head, *prev = NULL;

    while (t) {
        if (strcmp(t->id, key) == 0) {
            if (prev == NULL) head = t->next;
            else prev->next = t->next;

            free(t);
            saveOut("Deleted!\n");
            return;
        }
        prev = t;
        t = t->next;
    }

    saveOut("Not found!\n");
}

// ===== Count =====
int totalBooks() {
    int c = 0;
    struct Book *t = head;

    while (t) {
        c++;
        t = t->next;
    }
    return c;
}

// ===== Sort =====
void sortBooks() {
    struct Book *i, *j;
    char temp[100];

    for (i = head; i; i = i->next) {
        for (j = i->next; j; j = j->next) {
            if (strcmp(i->name, j->name) > 0) {
                strcpy(temp, i->name);
                strcpy(i->name, j->name);
                strcpy(j->name, temp);
            }
        }
    }

    saveOut("Sorted!\n");
}

// ===== Search by ID =====
void searchByID() {
    char key[20];

    printf("Enter ID: ");
    fgets(key, 20, stdin);
    key[strcspn(key, "\n")] = 0;

    struct Book *t = head;

    while (t) {
        if (strcmp(t->id, key) == 0) {
            printf("Found: %s\n", t->name);
            return;
        }
        t = t->next;
    }

    saveOut("Not found!\n");
}
