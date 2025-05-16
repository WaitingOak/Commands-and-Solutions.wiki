1. Check in which interface autoconfiguration is on.
2. Check for index (Idx) number of the interface with the command;

`netsh interface ipv4 show inter`

![260606991-2e1876aa-38e5-4d5b-a6c0-eb6e30a1c0a1](https://github.com/user-attachments/assets/36f16eeb-f164-414e-b007-f28eb1b2dc1a)

3. Run the command below with changing the ‘2’ with your index number;

`netsh interface ipv4 set interface 2 dadtransmits=0 store=persistent`

![260607028-dbb0c452-b498-4c01-9478-8b04f5d35cb3](https://github.com/user-attachments/assets/61cbab85-af65-48e2-9adb-f0bd3c7e666e)
