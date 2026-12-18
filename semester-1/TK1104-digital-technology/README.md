# TK1104 - Digital Technology

Introduction to digital technology and its fundamentals.

## Assignments

Assignments are graded either A-F or Pass/Fail.

- Assignment 1: Multiple choice test with 15 questions in person covering number systems (binary, hex
  and two's complement), text and multimedia representation, and how the machine computes.
  No files published.

  **Grade:** Pass

- [Assignment 2](assignments/assignment-2/): Group assignment (hands-on, in a Linux virtual machine) on
  Linux, email (SMTP), FTP and packet analysis, documented with annotated screenshots.
  - **Linux terminal:** Created and navigated folders, wrote and appended to files with redirection,
    printed file contents and copied files.
  - **SMTP and Wireshark:** Captured traffic on the loopback interface while sending an email by hand over
    SMTP to a local MailHog test server. Analysed the TCP handshake, flags, the message data and the SMTP
    reply codes, and the packets that close the connection.
  - **FTP:** Transferred a file from a public FTP test server and captured the session in Wireshark.
  - **Protocol layers:** Identified the application, transport and network layer in a captured packet,
    including protocols, ports, TCP flags, IP addresses and header length.
  - **TCP header:** Filled in the TCP header fields from a real packet.
  - **Presentation:** Presented our findings to other groups and supervisors.

  **Grade:** Pass

## Exam

- **Final exam:** Multiple choice exam with 89 questions in person, covering the whole course: number
  systems, text and multimedia representation, how the machine computes, operating systems, the Internet
  and the five-layer model, and the application, transport, network and link layers (DNS, HTTP, SMTP,
  TCP/UDP, IP addressing and subnetting, routing, ARP, Ethernet and Wi-Fi). A score of at least 54.09 %
  was required to pass, and all required assignments had to be approved to sit the exam.
  No files published.

  **Grade:** Pass

## What I learned

- Understand how data is represented and how a computer works at a low level (binary, hex,
  two's complement).
- Explain how the Internet works layer by layer, from DNS and HTTP down to Ethernet and Wi-Fi.
- Capture and analyse real network traffic in Wireshark, including TCP handshakes and SMTP and FTP sessions.
- See in practice why plaintext protocols like FTP and SMTP are a security risk, since everything is
  visible in the capture.
