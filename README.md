# Mobile-billing
A simple c program to find mobile bill
#include <stdio.h>

int main() {
    char phone[15];
    float local, std, sms, data, foreign;
    float total;
    
    float base = 399;
    float local_rate = 0.50;
    float std_rate = 1.00;
    float sms_rate = 1.00;
    float data_rate = 15.00;
    float foreign_rate = 15.00;

    printf("Enter Phone Number: ");
    scanf("%s", phone);

    printf("Enter Local Call Minutes: ");
    scanf("%f", &local);

    printf("Enter STD Call Minutes: ");
    scanf("%f", &std);

    printf("Enter SMS Count: ");
    scanf("%f", &sms);

    printf("Enter Extra Data Used (GB): ");
    scanf("%f", &data);

    printf("Enter Foreign Call Minutes: ");
    scanf("%f", &foreign);

    // Total Calculation
    total = base 
            + (local * local_rate)
            + (std * std_rate)
            + (sms * sms_rate)
            + (data * data_rate)
            + (foreign * foreign_rate);

    printf("\n============ BILL SUMMARY ============\n");
    printf("Phone Number                : %s\n", phone);
    printf("Base Plan Charges           : ₹%.2f\n", base);
    printf("Local Call Charges          : ₹%.2f\n", local * local_rate);
    printf("STD Call Charges            : ₹%.2f\n", std * std_rate);
    printf("SMS Charges                 : ₹%.2f\n", sms * sms_rate);
    printf("Data Charges                : ₹%.2f\n", data * data_rate);
    printf("Foreign Call Charges        : ₹%.2f\n", foreign * foreign_rate);
    printf("--------------------------------------\n");
    printf("TOTAL AMOUNT DUE            : ₹%.2f\n", total);
    printf("======================================\n");

    return 0;
}
