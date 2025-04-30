### Using semihosting 

<img width="875" alt="image" src="https://github.com/user-attachments/assets/c349a8fb-d34f-4c01-aa69-b41afadb9ce4" />

===========================

**1. Linker argument settings**

-specs=rdimon.specs -lc -lrdimon

<img width="459" alt="image" src="https://github.com/user-attachments/assets/b060bee2-10ee-4349-901e-3ef339cb09a7" />


**2. Debug configuration of your application**

**monitor arm semihosting enable**

<img width="417" alt="image" src="https://github.com/user-attachments/assets/0672f9cd-1a11-49d6-bb6a-c42575036dce" />

**3. in main.c use below codes**

extern void initialise_monitor_handles();

initialise_monitor_handles();

<img width="368" alt="image" src="https://github.com/user-attachments/assets/122f5c87-26f5-4c4a-8497-dfad9f0daee3" />

