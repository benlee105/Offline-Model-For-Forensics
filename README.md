# Offline-Model-For-Forensics
### Step 1
Install LM Studio from https://lmstudio.ai/  

### Step 2
Launch LM Studio and click Model search on the left pane  
  
<img width="187" height="28" alt="image" src="https://github.com/user-attachments/assets/e2e6259b-d456-4646-b754-6064d93e7d4b" />  

### Step 3
Test whichever offline model you want, Gemma 4 E4B smaller model seems pretty good
  
<img width="1326" height="418" alt="image" src="https://github.com/user-attachments/assets/608eeef7-ce99-4f74-88ef-68bdf5412201" />  
  
### Step 4
Download https://github.com/Beledarian/Beledarians_LM_Studio_Toolbox by clicking on Run in LM Studio
  
<img width="172" height="43" alt="image" src="https://github.com/user-attachments/assets/a8a6e080-4aaf-4355-b8fc-992caacb22d9" />  
  
### Step 5
Load your offline model. Set context length to around 20-30k and offload to GPU as much as you can
  
<img width="686" height="351" alt="image" src="https://github.com/user-attachments/assets/b7ab4501-2492-4a64-b085-8f7492f49feb" />
  
### Step 6
Launch a new chat, click the hammer icon at the bottom, check beledarians-lm-studio-tools  
  
<img width="328" height="189" alt="image" src="https://github.com/user-attachments/assets/35dc2750-75c8-4545-9e99-9d5424206ccb" />  
  
### Step 7
Left click the beledrians bubble and **make sure its purple**. Then right click the new beledrians bubble, click configure
  
<img width="316" height="91" alt="image" src="https://github.com/user-attachments/assets/2ac3a512-4f6c-4695-9ab3-347b7cc21bc3" />
  
### Step 8
Check Allow Terminal Execution, Allow Shell Command Execution
  
<img width="309" height="136" alt="image" src="https://github.com/user-attachments/assets/e48ea8f9-2431-4d55-b257-72800a9461bc" />

### Step 9
Press CTRL+E to toggle System Prompt and fill in a system prompt like "you are an AI assistant focused on performing Windows forensics tasks or cyber threat hunting. Tools are in D:\Tools\EricZimmermanTools"
  
<img width="842" height="172" alt="image" src="https://github.com/user-attachments/assets/d9f50912-fcde-4571-85fe-5b1cfc64eaff" />

### Step 10
Prompt it! E.g. with
1. in the EricZimmermanTools folder, there is PECmd.exe
2. I want you to run PECmd.exe with -d switch on D:
3. show me the output of the execution
4. then tell me your analysis of when the executable mentioned in the Prefetch file was last run

  
<img width="805" height="834" alt="image" src="https://github.com/user-attachments/assets/cdea68c3-aba2-462c-9ff5-f099f66ad951" />
