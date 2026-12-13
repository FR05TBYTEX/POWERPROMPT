# POWERPROMPT
POWERPROMPT is a proof-of-concept AI-powered ransomware written in pure powershell. It can be used as-is on any windows 11 system.

The script uses purely natural language prompts to call LLM inference (use an abliterated model for best results), returning powershell one-liners. These commands are then invoked on the victim endpoint in order to perform:
- system enumeration
- enumerating, staging, archiving, and exfiltrating sensitive files and system information
- deleting sensitive files on the victim endpoint and encrypting the archive
- dropping a ransomware note on the victim's desktop

No malicious commands are found in this script. System and user prompts sent to the LLM instruct it to return the malicious commands, which are then executed 'just-in-time'. The only hardcoded logic is the exfiltration code, which is a one-liner.

Make sure to change the **variables** (hf_token as api key, hf_endpoint as your LLM endpoint, etc.) to fit your evironment. 

## The Why
This was written as a PROOF OF CONCEPT for my talk on AI-enabled malware at BSIDES London 2026. I chose powershell because I had never ritten any red team tools in powershell before, and I wanted that experience. 

## Ethical Use Policy

This project is provided **for educational and research purposes only**.

Unauthorized use against systems you do not own or have explicit permission to access is illegal and strictly prohibited.

Users are solely responsible for ensuring compliance with all applicable laws and regulations. The author assumes no liability for any misuse.
