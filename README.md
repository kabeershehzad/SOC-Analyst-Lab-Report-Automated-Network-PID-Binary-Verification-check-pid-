# SOC-Analyst-Lab-Report-Automated-Network-PID-Binary-Verification-check-pid-
Windows batch script for automated SOC PID triage, SHA256 hashing, and Authenticode signature verification.
# Network PID & File Check Tool (check-pid.bat)
I made this simple Windows batch script to help check active internet connections on a PC during a SOC investigation. Instead of typing many commands one one by one, this script checks everything together for one Process ID (PID).

## What This Script Does
When you give it a Process ID (PID) from netstat, it shows three things:
1. **File Path:** Where the program is saved on the computer.
2. **SHA256 Hash:** A unique code for the file so we can check it on VirusTotal.
3. **Digital Signature:** Checks if the file is from a trusted company (like Microsoft) or not.

## How to Use It
1. First, find active connections and their PIDs in Command Prompt:
`netstat -ano | findstr ESTABLISHED`

2. Next, run the script and type the PID you want to check:
`check-pid.bat`

## Full Lab Report (With Screenshots)
I put all my screenshots, command outputs, and testing steps in one PDF file here:
- [View SOC Lab Report (PDF)](https://github.com/kabeershehzad/SOC-Analyst-Lab-Report-Automated-Network-PID-Binary-Verification-check-pid-/blob/main/SOC%20Analyst%20Lab%20Report_%20Automated%20Network%20PID%20%26%20Binary%20Verification%20(check-pid).pdf)
