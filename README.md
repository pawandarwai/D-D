#include <stdio.h>

int main() {
    int pid[20], at[20], bt[20], ct[20], tat[20], wt[20];
    int n, i, j, temp;
    int current_time = 0;
    float total_tat = 0, total_wt = 0;

    printf("Enter the total number of processes: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        pid[i] = i + 1;
        printf("\nFor Process P%d:\n", pid[i]);
        printf("  Enter Arrival Time (AT): ");
        scanf("%d", &at[i]);
        printf("  Enter Burst Time (BT)  : ");
        scanf("%d", &bt[i]);
    }

    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - i - 1; j++) {
            if (at[j] > at[j + 1]) {
                temp = at[j];
                at[j] = at[j + 1];
                at[j + 1] = temp;

                temp = bt[j];
                bt[j] = bt[j + 1];
                bt[j + 1] = temp;

                temp = pid[j];
                pid[j] = pid[j + 1];
                pid[j + 1] = temp;
            }
        }
    }

    for (i = 0; i < n; i++) {
        if (current_time < at[i]) {
            current_time = at[i];
        }

        ct[i] = current_time + bt[i];
        current_time = ct[i];

        tat[i] = ct[i] - at[i];
        wt[i] = tat[i] - bt[i];

        total_tat = total_tat + tat[i];
        total_wt = total_wt + wt[i];
    }

    printf("\nProcess\tAT\tBT\tCT\tTAT\tWT\n");
    printf("--------------------------------------------\n");
    for (i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n", 
               pid[i], at[i], bt[i], ct[i], tat[i], wt[i]);
    }

    printf("\nAverage Turnaround Time = %.2f", total_tat / n);
    printf("\nAverage Waiting Time    = %.2f\n", total_wt / n);

    return 0;
}