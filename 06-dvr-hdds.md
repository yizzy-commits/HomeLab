# Using old DVR HDDs

<h2>Context</h2>

A year or two ago my family stopped our cable TV subscription. But instead of taking back the two DVRs, they just said we could trash them ourselves. Being that I was already in college by that point my mind went to figuring our how I could make use of this old hardware. I saw a video online about harvesting HDDs from scrapped DVRs and decided to give it a shot. After much prying and plastic flying across the room I was able to safely extract the hard drives. Then time passed and the drives just sat in my drawer bagged up and staying cool but with no purpose. Until now..

I bought a SATA to USB + power connector and can now connect to them without internally mounting them.

Specifications:

Seagate, Video 3.5 HDD, 1000 GB, 2015

Seagate, Video 3.5 HDD, 500 GB, 2016


<h2>Goal</h2>

- Check the health of the two DVR hard drives
- Utilize what is healthy for storage in my homelab (NAS?)

<h2>Health Check</h2>

We first need to see if the Drives are in working order & any potential future issues. We will be working in our Windows Powershell terminal. Also, we are going to start with the 1TB drive.

<h3>What does Windows see?</h3>

We can run this command to list the disks neatly:

```powershell
Get-Disk | Format-Table Number, FriendlyName, BusType, Size, PartitionStyle, OperationalStatus
```

<img width="1240" height="191" alt="image" src="https://github.com/user-attachments/assets/6d101eb2-6f7a-45e4-a80b-8b1cec1c22a5" />

The BusType most likely registered the name of the adapter instead of the HDD. That's fine. Our biggest win is knowing the number. For our drive/adapter that is #2. 

<h2>smartmontools</h2>

For a deep dive into the HDD health we will use a CLI tool called smartmontools. 

To install:

```powershell
winget install --id smartmontools.smartmontools -e
```

We close PowerShell, reopen it as Administrator so it can find the new program, then run:

```powershell
smartctl -a -d sat /dev/pd2  
```

-a prints all the SMART info, -d specifies the connection is sata since it might get confused with the adapter, and /dev/pd2 means Windows physical disk 2. Without the -d sat flag then the command doesn't work for me.

What to look for:

Attributes

- 5 Reallocated_Sector_Ct (bad sectors replaced)	0
- 197 Current_Pending_Sector (sectors it's struggling to read)	0
- 198 Offline_Uncorrectable (unreadable sectors)	0
- 199 UDMA_CRC_Error_Count	Low and not rising; usually a cable or adapter problem
- 9 Power_On_Hours	No pass/fail, but DVR drives can have a lot

The attributes looked good and we got the "PASSED". I will focus on specific notes for each drive in another section.

Next we do a long test which scans the whole surface and takes a few hours:

```powershell
smartctl -t long -d sat /dev/pd2
```

To check on it we can do two commands:

```powershell
smartctl -l selftest -d sat /dev/pd2
```

<img width="1155" height="157" alt="image" src="https://github.com/user-attachments/assets/c03d647d-4a91-4dbc-9345-b927d5c45ba3" />

OR...

```powershell
smartctl -c -d sat /dev/pd2
```

<img width="991" height="257" alt="image" src="https://github.com/user-attachments/assets/a983b787-a13f-4ba9-ba62-e2274f58b037" />

When it is finished we want to see under Status - "Completed without error"

<img width="902" height="140" alt="image" src="https://github.com/user-attachments/assets/b3128044-86e5-444a-8be5-bbf7eec71b09" />


