# Reviewing-Unallocated-Space-Extracting-Data-with-Tools-Digital-Investigation-Processes
# NMAE : PRIYADARSHINI K
# REG NO : 212224100046
# DATE : 30.11.2026
## AIM:
To review unallocated space in a disk image, extract data using forensic tools, and understand the digital investigation process.
## REQUIREMENTS
- Autopsy or FTK Imager
- Sleuth Kit (TSK)
- Hex Editor (e.g., HxD)
- Operating System: Windows 10/11 or Linux (Kali preferred)
## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Load into Autopsy or Sleuth Kit]
    B --> C[Identify Unallocated Space]
    C --> D[Scan for Data Signatures]
    D --> E[Carve and Recover Files]
    E --> F[Analyze Recovered Data]
    F --> G[Document Findings in Report]
```
## DESIGN STEPS:
### Step 1 (Acquire Evidence Image):
- Obtain the disk image in ```.dd``` or ```.E01``` format from a trusted forensic acquisition process.
- Verify hash values (MD5/SHA256) to maintain integrity.

### Step 2(Load Image into Forensic Tool):
- Open Autopsy or FTK Imager.
- Create a new case and add the evidence image.

### Step 3(Locate Unallocated Space):
- Navigate to the partition structure view.
- Identify sectors not assigned to any partition (unallocated).
### Step 4(Analyze & Carve Data):
- Use built-in data carving tools to search for file signatures (JPEG, DOCX, PDF, etc.).
- Preview carved files for relevance.
  
## PROGRAM:
| Step | Action                     | Tool Used                   | Output                       |
| ---- | -------------------------- | --------------------------- | ---------------------------- |
| 1    | Load disk image            | Autopsy / FTK Imager        | Partition & unallocated view |
| 2    | Identify unallocated space | Autopsy File System View    | Sector ranges                |
| 3    | Data carving               | Autopsy Data Carving Module | Recovered files              |
| 4    | Export evidence            | Autopsy Export Option       | File copies for analysis     |


## OUTPUT:
Unallocated Space Analysis and Extracted Data Report
<img width="1917" height="1198" alt="Screenshot 2026-08-31 142816" src="https://github.com/user-attachments/assets/cb4c29bc-b015-4ae2-a89a-73d3168f208f" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 142743" src="https://github.com/user-attachments/assets/a90265ab-52cf-4c3d-88af-f901b4e9c69c" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 142728" src="https://github.com/user-attachments/assets/eeae0623-9310-40db-a0f3-45bc3b15c5c6" />
<img width="1917" height="1197" alt="Screenshot 2026-08-31 142718" src="https://github.com/user-attachments/assets/b76645d9-7918-483e-8359-c3dc9e343f03" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 142625" src="https://github.com/user-attachments/assets/d7288467-d2f4-4f17-8e56-2f0164ec916f" />
<img width="1917" height="1198" alt="Screenshot 2026-08-31 142537" src="https://github.com/user-attachments/assets/cf1bfd88-e46f-4a27-a97c-0156512f5e37" />
<img width="1917" height="1192" alt="Screenshot 2026-08-31 142518" src="https://github.com/user-attachments/assets/20e3bf34-1964-4da6-8390-eadd7fdd3f5e" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115240" src="https://github.com/user-attachments/assets/2221dd79-dd52-44f5-aae2-3dba238b990d" />
<img width="990" height="672" alt="Screenshot 2026-08-27 115222" src="https://github.com/user-attachments/assets/1ca87231-523f-4b6a-b24c-59eb661f285d" />

## RESULT:
The unallocated space was successfully analyzed, data was extracted, and the digital investigation process was followed effectively.

