# linked-list
menu for linked list (creation,insertion,display and delete)
#include <stdio.h>
#include<stdlib.h>
struct node{
    int data;
    struct node* next;
};
struct node* START=NULL;
 void create();
 void display();
 void insert();
int main() {
    int choice;
    do {
        printf("enter choice \n 0 for creation \n1 to insert \n2 for delete \n3 for display\n4 to exit\n");
        scanf("%d", &choice);

        switch (choice) {
            case 0: printf("you are in creation mode\n");
                    create();
                    break;
            case 1: printf(" you are in insert mode\n");
                    insert();
                    // insert function can be added here
                    break;
            case 2: printf(" you are in delete mode\n");
                    // delete function can be added here
                    break;
            case 3: printf("you are in display mode\n");
                    display();
                    break;
            case 4: printf("exiting\n");
                    exit(0);
            default: printf("enter correct/valid choice\n");
        }
    } while (1);

    return 0;
}
    

void create()
{
    struct node *temp, *ptr;
    temp = (struct node*)malloc(sizeof(struct node));
    if (temp == NULL)
    {
        printf("memory could not be allocated");
    }
    else
    {
        printf("enter data to be inserted: ");
        scanf("%d", &temp->data);
        temp->next = NULL;
        if (START == NULL)
        {
            START = temp;
        }
        else
        {
            ptr = START;
            while (ptr->next != NULL)
            {
                ptr = ptr->next;
            }
            ptr->next = temp;
        }
    }
}
void display()
{
    struct node* temp1;
    temp1=START;
    while(temp1!=NULL)
    {
        printf("%d\n",temp1->data);
        temp1=temp1->next;
    }
}
void insert()
{
    struct node *temp2, *ptr1;
    temp2 = (struct node*)malloc(sizeof(struct node));
    if (temp2 == NULL)
    {
        printf("memory could not be allocated");
    }
    else
    {
        printf("enter data to be inserted: ");
        scanf("%d", &temp2->data);
        temp2->next = NULL;
        if (START == NULL)
        {
            START = temp2;
        }
        else
        {
            ptr1 = START;
            while (ptr1->next != NULL)
            {
                ptr1 = ptr1->next;
            }
            ptr1->next = temp2;
        }
    }
}
