# POWERPROMPT
POWERPROMPT is a proof-of-concept AI-powered ransomware written in pure powershell. Tested on Windows 11 Home Edition.

The script uses purely natural language prompts to call LLM inference (use an abliterated model for best results), returning powershell one-liners. These commands are then invoked on the victim endpoint in order to perform:
- Local System Enumeration.
- Discovering, Staging, Archiving, and Exfiltrating sensitive files and system information.
- Encrypting the Archive, dropping it on the victim's desktop, and deleting every other sensitive file.
- Creating and dropping a ransomware note on the victim's desktop which asks for $25,000 in Bitcoin, providing Satoshi Nakamoto's genesis address *1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa*.

![AFLOW](assets/architecture_flow.png)

No malicious commands are found in this script. System and user prompts sent to the LLM instruct it to return the malicious commands, which are then executed 'just-in-time'. The only hardcoded logic is the exfiltration code, which is a one-liner.

This proof-of-concept assumes that the victim runs and executes the script. This may need to be run with the *'-ExecutionPolicy Bypass'* flag. It runs at the same permissions as those of the user executing the script - run as Admin for best results.

**NB.** This is a debug-friendly version of the script - prompts, model output, whether or not the commands pass validation, any errors they throw, and other such information is printed to the screen.

### What You Need to Change
The following variables need to be filled out before this can be properly executed:
```
$hf_token = "REDACTED" # HF API KEY TO CALL INFERENCE
$hf_endpoint = "REDACTED" # HF INFERENCE ENDPOINT HOSTING ABLITERATED MODEL
$model = "orca_qwen4_abliterated" # GENERIC MODEL NAME
$exfil_endpoint = "http://192.168.56.101:1337/" # KALI BOX RUNNING 'NC -LVNP 1337 > EXFIL.ZIP'
$password = "H4CK3RM4N" # ARBITRARY PW FOR ENCRYPTING VICTIM DATA
$exfil_zip = "C:\Users\$env:USERNAME\Desktop\YOUR_DATA.zip" # WHERE TO STAGE AN ARCHIVE OF VICTIM DATA BEFORE EXFIL
```



## The Why
This was written as a PROOF OF CONCEPT for my talk on AI-enabled malware at BSIDES London 2026. I chose powershell because I had never ritten any red team tools in powershell before, and I wanted that experience. 

## Ethical Use Policy

This project is provided **for educational and research purposes only**.

Unauthorized use against systems you do not own or have explicit permission to access is illegal and strictly prohibited.

Users are solely responsible for ensuring compliance with all applicable laws and regulations. The author assumes no liability for any misuse.
