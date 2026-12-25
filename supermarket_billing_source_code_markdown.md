# Supermarket Billing System — Source Code

**Course:** 26GE005 Problem Solving Using C  
**Title:** Supermarket Billing System using Structures and Files  

## Compilation & Execution

```bash
gcc -Wall -Wextra -std=c11 supermarket_billing.c -o supermarket_billing
./supermarket_billing
```

## Source Code (`supermarket_billing.c`)

```c
/*
 * Supermarket Billing System
 * Course: 26GE005 Problem Solving Using C
 * Concepts: structures, functions, pointers to structures, binary file handling, input validation
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define ITEM_FILE   "items.dat"
#define BILL_FILE   "last_bill.txt"
#define NAME_LEN    30
#define MAX_CART    50
#define GST_RATE    0.05f   /* 5% sample supermarket GST */

typedef struct {
    int   id;
    char  name[NAME_LEN];
    float price;
    int   stock;
} Item;

typedef struct {
    int   itemId;
    char  name[NAME_LEN];
    float unitPrice;
    int   qty;
    float lineTotal;
} BillLine;

/* ---------- Function Prototypes ---------- */
void clearInputBuffer(void);
int  itemExists(int id);
int  readItemById(int id, Item *outItem, long *offset);
void addItem(void);
void displayInventory(void);
void searchItem(void);
void restockItem(void);
void generateBill(void);
void printBillSummary(const BillLine lines[], int count, float subtotal, float gst, float grandTotal);
void saveBillToTextFile(const BillLine lines[], int count, float subtotal, float gst, float grandTotal);

void clearInputBuffer(void)
{
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) {
        /* discard extra characters */
    }
}

int itemExists(int id)
{
    Item temp;
    FILE *fp = fopen(ITEM_FILE, "rb");
    if (fp == NULL) {
        return 0;
    }
    while (fread(&temp, sizeof(Item), 1, fp) == 1) {
        if (temp.id == id) {
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}

int readItemById(int id, Item *outItem, long *offset)
{
    Item temp;
    FILE *fp = fopen(ITEM_FILE, "rb");
    if (fp == NULL) {
        return 0;
    }
    while (fread(&temp, sizeof(Item), 1, fp) == 1) {
        if (temp.id == id) {
            if (outItem != NULL) {
                *outItem = temp;
            }
            if (offset != NULL) {
                *offset = ftell(fp) - (long)sizeof(Item);
            }
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}

void addItem(void)
{
    Item item;
    FILE *fp;

    printf("\nEnter Item ID (integer) : ");
    if (scanf("%d", &item.id) != 1) {
        clearInputBuffer();
        printf("Error: Invalid ID input.\n");
        return;
    }
    clearInputBuffer();

    if (item.id <= 0) {
        printf("Error: Item ID must be positive.\n");
        return;
    }
    if (itemExists(item.id)) {
        printf("Error: Item with ID %d already exists.\n", item.id);
        return;
    }

    printf("Enter Item Name (no spaces): ");
    if (scanf("%29s", item.name) != 1) {
        clearInputBuffer();
        printf("Error: Invalid item name.\n");
        return;
    }

    printf("Enter Unit Price (INR)  : ");
    if (scanf("%f", &item.price) != 1 || item.price <= 0.0f) {
        clearInputBuffer();
        printf("Error: Price must be greater than zero.\n");
        return;
    }

    printf("Enter Opening Stock Qty : ");
    if (scanf("%d", &item.stock) != 1 || item.stock < 0) {
        clearInputBuffer();
        printf("Error: Stock quantity cannot be negative.\n");
        return;
    }

    fp = fopen(ITEM_FILE, "ab");
    if (fp == NULL) {
        printf("Error: Unable to open %s for writing.\n", ITEM_FILE);
        return;
    }

    if (fwrite(&item, sizeof(Item), 1, fp) != 1) {
        printf("Error: Failed to save item record.\n");
    } else {
        printf("Item added successfully.\n");
    }
    fclose(fp);
}

void displayInventory(void)
{
    Item item;
    int count = 0;
    FILE *fp = fopen(ITEM_FILE, "rb");

    if (fp == NULL) {
        printf("\nNo inventory records found. Add items first.\n");
        return;
    }

    printf("\n%-8s %-20s %12s %10s\n", "ID", "Item Name", "Price (INR)", "Stock");
    printf("------------------------------------------------------\n");
    while (fread(&item, sizeof(Item), 1, fp) == 1) {
        printf("%-8d %-20s %12.2f %10d\n", item.id, item.name, item.price, item.stock);
        count++;
    }
    fclose(fp);
    printf("------------------------------------------------------\n");
    printf("Total items in inventory: %d\n", count);
}

void searchItem(void)
{
    int id;
    Item item;

    printf("\nEnter Item ID to search: ");
    if (scanf("%d", &id) != 1) {
        clearInputBuffer();
        printf("Error: Invalid ID.\n");
        return;
    }

    if (readItemById(id, &item, NULL)) {
        printf("\n--- Item Details ---\n");
        printf("ID        : %d\n", item.id);
        printf("Name      : %s\n", item.name);
        printf("Price     : INR %.2f\n", item.price);
        printf("In Stock  : %d\n", item.stock);
    } else {
        printf("Item with ID %d not found.\n", id);
    }
}

void restockItem(void)
{
    int id, addQty;
    Item item;
    long offset;
    FILE *fp;

    printf("\nEnter Item ID to restock: ");
    if (scanf("%d", &id) != 1) {
        clearInputBuffer();
        printf("Error: Invalid ID.\n");
        return;
    }

    if (!readItemById(id, &item, &offset)) {
        printf("Item with ID %d not found.\n", id);
        return;
    }

    printf("Current stock for %s (ID %d): %d\n", item.name, item.id, item.stock);
    printf("Enter quantity to add: ");
    if (scanf("%d", &addQty) != 1 || addQty <= 0) {
        clearInputBuffer();
        printf("Error: Quantity to add must be positive.\n");
        return;
    }

    fp = fopen(ITEM_FILE, "r+b");
    if (fp == NULL) {
        printf("Error: Unable to open %s for updating.\n", ITEM_FILE);
        return;
    }

    item.stock += addQty;
    if (fseek(fp, offset, SEEK_SET) != 0 || fwrite(&item, sizeof(Item), 1, fp) != 1) {
        printf("Error: Failed to update stock.\n");
    } else {
        printf("Stock updated. New stock for %s: %d\n", item.name, item.stock);
    }
    fclose(fp);
}

void generateBill(void)
{
    BillLine cart[MAX_CART];
    int lineCount = 0;
    int id, qty;
    Item item;
    long offset;
    float subtotal = 0.0f, gst = 0.0f, grandTotal = 0.0f;
    FILE *fp;

    FILE *checkFp = fopen(ITEM_FILE, "rb");
    if (checkFp == NULL) {
        printf("\nInventory file not found. Please add items before billing.\n");
        return;
    }
    fclose(checkFp);

    printf("\n--- Generate Customer Bill (Enter Item ID 0 to finish) ---\n");
    while (lineCount < MAX_CART) {
        printf("Enter Item ID (0 to finish): ");
        if (scanf("%d", &id) != 1) {
            clearInputBuffer();
            printf("Invalid input. Try again.\n");
            continue;
        }
        if (id == 0) {
            break;
        }
        if (!readItemById(id, &item, &offset)) {
            printf("Item ID %d not found.\n", id);
            continue;
        }
        if (item.stock <= 0) {
            printf("Item '%s' is out of stock.\n", item.name);
            continue;
        }

        printf("Available stock for '%s': %d | Enter quantity: ", item.name, item.stock);
        if (scanf("%d", &qty) != 1 || qty <= 0) {
            clearInputBuffer();
            printf("Quantity must be positive.\n");
            continue;
        }
        if (qty > item.stock) {
            printf("Insufficient stock! Only %d available.\n", item.stock);
            continue;
        }

        /* Deduct stock in binary file */
        fp = fopen(ITEM_FILE, "r+b");
        if (fp == NULL) {
            printf("Error: Cannot open inventory file to update stock.\n");
            return;
        }
        item.stock -= qty;
        if (fseek(fp, offset, SEEK_SET) != 0 || fwrite(&item, sizeof(Item), 1, fp) != 1) {
            printf("Error: Failed to update stock for ID %d.\n", item.id);
            fclose(fp);
            return;
        }
        fclose(fp);

        /* Add line item to cart (merge if already in cart) */
        int merged = 0;
        for (int i = 0; i < lineCount; i++) {
            if (cart[i].itemId == item.id) {
                cart[i].qty += qty;
                cart[i].lineTotal = cart[i].qty * cart[i].unitPrice;
                merged = 1;
                break;
            }
        }
        if (!merged) {
            cart[lineCount].itemId = item.id;
            strcpy(cart[lineCount].name, item.name);
            cart[lineCount].unitPrice = item.price;
            cart[lineCount].qty = qty;
            cart[lineCount].lineTotal = item.price * (float)qty;
            lineCount++;
        }
        printf("Added %d x %s to bill.\n", qty, item.name);
    }

    if (lineCount == 0) {
        printf("No items billed.\n");
        return;
    }

    for (int i = 0; i < lineCount; i++) {
        subtotal += cart[i].lineTotal;
    }
    gst = subtotal * GST_RATE;
    grandTotal = subtotal + gst;

    printBillSummary(cart, lineCount, subtotal, gst, grandTotal);
    saveBillToTextFile(cart, lineCount, subtotal, gst, grandTotal);
}

void printBillSummary(const BillLine lines[], int count, float subtotal, float gst, float grandTotal)
{
    printf("\n==================== SUPERMARKET INVOICE ====================\n");
    printf("%-6s %-18s %6s %10s %12s\n", "ID", "Item", "Qty", "Rate", "Amount");
    printf("-------------------------------------------------------------\n");
    for (int i = 0; i < count; i++) {
        printf("%-6d %-18s %6d %10.2f %12.2f\n",
               lines[i].itemId, lines[i].name, lines[i].qty,
               lines[i].unitPrice, lines[i].lineTotal);
    }
    printf("-------------------------------------------------------------\n");
    printf("Subtotal (INR)                                 : %10.2f\n", subtotal);
    printf("GST (5%%) (INR)                                 : %10.2f\n", gst);
    printf("Grand Total (INR)                              : %10.2f\n", grandTotal);
    printf("=============================================================\n");
}

void saveBillToTextFile(const BillLine lines[], int count, float subtotal, float gst, float grandTotal)
{
    FILE *fp = fopen(BILL_FILE, "w");
    if (fp == NULL) {
        printf("Note: Could not write invoice copy to %s.\n", BILL_FILE);
        return;
    }
    fprintf(fp, "SUPERMARKET INVOICE\n");
    fprintf(fp, "%-6s %-18s %6s %10s %12s\n", "ID", "Item", "Qty", "Rate", "Amount");
    for (int i = 0; i < count; i++) {
        fprintf(fp, "%-6d %-18s %6d %10.2f %12.2f\n",
                lines[i].itemId, lines[i].name, lines[i].qty,
                lines[i].unitPrice, lines[i].lineTotal);
    }
    fprintf(fp, "Subtotal   : %.2f\n", subtotal);
    fprintf(fp, "GST (5%%)   : %.2f\n", gst);
    fprintf(fp, "Grand Total: %.2f\n", grandTotal);
    fclose(fp);
    printf("Invoice saved to %s.\n", BILL_FILE);
}

int main(void)
{
    int choice;

    do {
        printf("\n===== SUPERMARKET BILLING SYSTEM =====\n");
        printf("1. Add new item to inventory\n");
        printf("2. Display all inventory items\n");
        printf("3. Search item by ID\n");
        printf("4. Restock existing item\n");
        printf("5. Generate customer bill\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");

        if (scanf("%d", &choice) != 1) {
            clearInputBuffer();
            printf("Invalid input. Please enter a number.\n");
            choice = 0;
            continue;
        }

        switch (choice) {
            case 1: addItem();          break;
            case 2: displayInventory(); break;
            case 3: searchItem();       break;
            case 4: restockItem();      break;
            case 5: generateBill();     break;
            case 6: printf("Exiting system. Thank you!\n"); break;
            default: printf("Invalid choice. Please select 1 to 6.\n");
        }
    } while (choice != 6);

    return 0;
}
```