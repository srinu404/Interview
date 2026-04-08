import { useState } from "react";

const data = {
  Network: {
    icon: "🌐",
    color: "#00d4ff",
    levels: {
      Basic: [
        {
          q: "What is an IP Address?",
          a: "A unique number assigned to every device on a network so they can communicate.",
          example: "Like your home address — so the internet knows where to deliver your data. E.g., 192.168.1.1"
        },
        {
          q: "What is the difference between TCP and UDP?",
          a: "TCP is reliable (confirms delivery). UDP is fast but no confirmation.",
          example: "TCP = WhatsApp message with 'delivered' tick. UDP = Live cricket score stream — speed over accuracy."
        },
        {
          q: "What is DNS?",
          a: "Domain Name System converts domain names into IP addresses.",
          example: "When you type google.com, DNS translates it to 142.250.182.46 so your computer can connect."
        },
        {
          q: "What is a MAC Address?",
          a: "A hardware address burned into a network card, unique to every device.",
          example: "Like your phone's IMEI number — permanent identifier at hardware level."
        },
        {
          q: "What is a Router vs Switch?",
          a: "Router connects different networks (LAN to internet). Switch connects devices within the same network.",
          example: "Router = post office connecting cities. Switch = internal mail sorter inside one office."
        },
        {
          q: "What is DHCP?",
          a: "Dynamic Host Configuration Protocol automatically assigns IP addresses to devices.",
          example: "When you connect to WiFi, DHCP gives your phone an IP automatically without manual setup."
        },
      ],
      Intermediate: [
        {
          q: "What is the OSI Model?",
          a: "7-layer model: Physical, Data Link, Network, Transport, Session, Presentation, Application.",
          example: "Layer 7 = Browser. Layer 4 = TCP/UDP. Layer 3 = Router. Layer 1 = Cable/WiFi signal."
        },
        {
          q: "What is a Subnet Mask?",
          a: "It divides an IP address into network portion and host portion.",
          example: "192.168.1.0/24 — first 24 bits = network ID, last 8 bits = 254 usable host addresses."
        },
        {
          q: "What is NAT?",
          a: "Network Address Translation maps private IPs to a single public IP for internet access.",
          example: "Your home has 5 devices but only one public IP — NAT handles the mapping for all of them."
        },
        {
          q: "What is the difference between HTTP and HTTPS?",
          a: "HTTP is unencrypted. HTTPS uses SSL/TLS encryption to secure data in transit.",
          example: "HTTP = postcard anyone can read. HTTPS = sealed envelope only sender and receiver can open."
        },
        {
          q: "What is a VLAN?",
          a: "Virtual LAN logically segments a physical network into isolated groups.",
          example: "HR and Engineering on same switch but different VLANs — they can't see each other's traffic."
        },
        {
          q: "What is BGP?",
          a: "Border Gateway Protocol is the routing protocol used between ISPs to route traffic across the internet.",
          example: "BGP is what makes your data take the best path from India to a server in the US."
        },
      ],
      Advanced: [
        {
          q: "What is a DDoS attack and how is it mitigated?",
          a: "Distributed Denial of Service floods a server with traffic from many sources to crash it. Mitigated via rate limiting, CDN, traffic scrubbing centers.",
          example: "1 million bots all hitting a website at once — tools like Cloudflare absorb and filter junk traffic."
        },
        {
          q: "What is ARP Poisoning?",
          a: "Attacker sends fake ARP replies to link their MAC to a legitimate IP, intercepting traffic.",
          example: "Attacker tricks devices into thinking attacker's laptop is the gateway — all traffic flows through them."
        },
        {
          q: "Explain Zero Trust Network Architecture",
          a: "Never trust, always verify — every user and device must authenticate regardless of location.",
          example: "Even if you're inside the office network, you still need MFA to access each application."
        },
        {
          q: "What is MPLS?",
          a: "Multi-Protocol Label Switching uses labels to speed up and shape traffic across enterprise WANs.",
          example: "Instead of checking IP each hop, MPLS just reads the label — much faster for large corporate networks."
        },
      ]
    }
  },
  Linux: {
    icon: "🐧",
    color: "#ffcc00",
    levels: {
      Basic: [
        {
          q: "What is the Linux file system structure?",
          a: "Everything starts from root /. Key dirs: /etc (configs), /var (logs), /home (users), /bin (commands), /tmp (temporary).",
          example: "Log files are in /var/log/. System configs are in /etc/. User files in /home/username/."
        },
        {
          q: "What does chmod do?",
          a: "Changes file permissions — read (r=4), write (w=2), execute (x=1) for owner, group, others.",
          example: "chmod 755 script.sh = owner can read/write/execute, group and others can only read/execute."
        },
        {
          q: "What is grep used for?",
          a: "Searches for patterns/text inside files or command output.",
          example: "grep 'error' /var/log/syslog — finds all lines with 'error' in the system log."
        },
        {
          q: "What is the difference between > and >>?",
          a: "> overwrites a file. >> appends to a file.",
          example: "echo 'hello' > file.txt (replaces content). echo 'world' >> file.txt (adds to end)."
        },
        {
          q: "What is ps and top command?",
          a: "ps shows running processes snapshot. top shows real-time live process monitor.",
          example: "ps aux | grep nginx — find if nginx is running. top — see which process is eating CPU."
        },
        {
          q: "What is sudo?",
          a: "Allows a permitted user to run commands as root (superuser) temporarily.",
          example: "sudo apt install nginx — installs nginx with root privileges without being root permanently."
        },
      ],
      Intermediate: [
        {
          q: "What is a cron job?",
          a: "Scheduled task that runs automatically at defined times using crontab.",
          example: "0 2 * * * /backup.sh — runs backup script every day at 2 AM automatically."
        },
        {
          q: "How do you check open ports in Linux?",
          a: "Use netstat -tulnp or ss -tulnp to see all listening ports and their processes.",
          example: "netstat -tulnp | grep 80 — check if something is listening on port 80 (HTTP)."
        },
        {
          q: "What is iptables?",
          a: "Linux firewall tool that controls incoming and outgoing network traffic using rules.",
          example: "iptables -A INPUT -p tcp --dport 22 -j ACCEPT — allow SSH traffic on port 22."
        },
        {
          q: "What is the difference between hard link and soft link?",
          a: "Hard link points directly to inode (data). Soft link (symlink) points to file path.",
          example: "Symlink is like a desktop shortcut. Hard link is like having two names for the same file."
        },
        {
          q: "How do you monitor logs in real time?",
          a: "Use tail -f /var/log/filename to stream new log entries live as they appear.",
          example: "tail -f /var/log/auth.log — watch live SSH login attempts on your server."
        },
        {
          q: "What is SSH and how does key-based auth work?",
          a: "Secure Shell for remote login. Key auth uses public/private key pair instead of password.",
          example: "Generate keys with ssh-keygen, put public key on server — login without typing password securely."
        },
      ],
      Advanced: [
        {
          q: "What is SELinux?",
          a: "Security-Enhanced Linux — mandatory access control system that enforces strict policy on processes.",
          example: "Even if Apache is compromised, SELinux prevents it from reading /etc/passwd — confined to its context."
        },
        {
          q: "Explain Linux boot process",
          a: "BIOS/UEFI → GRUB bootloader → Kernel loads → initramfs → systemd/init → login prompt.",
          example: "If system hangs at boot, check GRUB config or initramfs — these are the first things loaded."
        },
        {
          q: "What is strace and how is it used in security?",
          a: "Traces all system calls made by a process — used to analyze malware behavior or debug issues.",
          example: "strace -p 1234 — attach to running process and see exactly what files it's reading or network calls it makes."
        },
        {
          q: "How do you harden a Linux server?",
          a: "Disable root SSH, use key auth, enable firewall, remove unused packages, update regularly, enable auditd.",
          example: "Set PermitRootLogin no in /etc/ssh/sshd_config — prevents attacker from brute-forcing root directly."
        },
      ]
    }
  },
  AWS: {
    icon: "☁️",
    color: "#ff9900",
    levels: {
      Basic: [
        {
          q: "What is AWS EC2?",
          a: "Elastic Compute Cloud — virtual servers in the cloud you can rent and scale as needed.",
          example: "Instead of buying a physical server, you spin up an EC2 instance in 2 minutes and pay per hour."
        },
        {
          q: "What is S3?",
          a: "Simple Storage Service — object storage for files, images, backups with unlimited capacity.",
          example: "Store your website images, database backups, or log files in S3 — accessible from anywhere."
        },
        {
          q: "What is IAM?",
          a: "Identity and Access Management — controls who can access what in AWS.",
          example: "Create an IAM user for a developer that can only access S3 — not EC2 or databases."
        },
        {
          q: "What is a Security Group in AWS?",
          a: "Virtual firewall for EC2 instances — controls inbound and outbound traffic rules.",
          example: "Allow port 80 and 443 from anywhere, but allow port 22 (SSH) only from your office IP."
        },
        {
          q: "What is AWS VPC?",
          a: "Virtual Private Cloud — your own isolated network inside AWS where you place resources.",
          example: "Databases go in private subnet (no internet). Web servers go in public subnet. VPC keeps them separated."
        },
        {
          q: "What is the difference between regions and availability zones?",
          a: "Region = geographic location (Mumbai). Availability Zone = isolated data center within that region.",
          example: "AWS Mumbai region has 3 AZs — if one data center fails, your app stays up in the other two."
        },
      ],
      Intermediate: [
        {
          q: "What is AWS CloudTrail?",
          a: "Logs all API calls and user activity across your AWS account for auditing and security.",
          example: "If someone deletes an S3 bucket, CloudTrail records who did it, from which IP, at what time."
        },
        {
          q: "What is AWS GuardDuty?",
          a: "AI-powered threat detection service that monitors for malicious activity in your AWS environment.",
          example: "GuardDuty alerts if an EC2 instance starts making suspicious DNS queries — possible malware infection."
        },
        {
          q: "What is AWS WAF?",
          a: "Web Application Firewall — protects web apps from common attacks like SQL injection and XSS.",
          example: "WAF blocks requests containing 'SELECT * FROM' in parameters — stops SQL injection automatically."
        },
        {
          q: "What is the difference between NACLs and Security Groups?",
          a: "NACLs are stateless subnet-level firewall. Security Groups are stateful instance-level firewall.",
          example: "Security Group allows return traffic automatically. NACL needs explicit inbound AND outbound rules."
        },
        {
          q: "What is AWS KMS?",
          a: "Key Management Service — creates and manages encryption keys for your AWS data.",
          example: "Encrypt S3 buckets, EBS volumes, RDS databases using KMS keys — you control who decrypts what."
        },
        {
          q: "What is Auto Scaling?",
          a: "Automatically adds or removes EC2 instances based on load to maintain performance and save cost.",
          example: "During cricket World Cup, 10x traffic hits your app — Auto Scaling launches more servers automatically."
        },
      ],
      Advanced: [
        {
          q: "What is AWS Inspector?",
          a: "Automated security assessment service that scans EC2 and containers for vulnerabilities and misconfigurations.",
          example: "Inspector finds that your EC2 has an unpatched OpenSSL version and reports it with severity score."
        },
        {
          q: "Explain AWS Shared Responsibility Model",
          a: "AWS secures the cloud infrastructure. You secure everything inside it — OS, apps, data, IAM policies.",
          example: "AWS patches the hypervisor. You patch your EC2's OS, configure security groups, encrypt your data."
        },
        {
          q: "What is AWS Security Hub?",
          a: "Central security dashboard aggregating findings from GuardDuty, Inspector, Macie into one place.",
          example: "Instead of checking 5 security tools separately, Security Hub shows all alerts in one unified view."
        },
        {
          q: "How do you secure an S3 bucket?",
          a: "Block public access, enable versioning, enable server-side encryption, use bucket policies, enable access logging.",
          example: "A misconfigured public S3 bucket leaked millions of records — always enable 'Block All Public Access' setting."
        },
      ]
    }
  },
  Cybersecurity: {
    icon: "🔒",
    color: "#ff4d6d",
    levels: {
      Basic: [
        {
          q: "What is CIA Triad?",
          a: "Confidentiality (only authorized access), Integrity (data not tampered), Availability (system accessible when needed).",
          example: "Encrypting a file = Confidentiality. Checksums = Integrity. Backups = Availability."
        },
        {
          q: "What is phishing?",
          a: "Social engineering attack using fake emails/websites to trick users into revealing credentials.",
          example: "You get an email saying 'Your SBI account is locked, login here' — the link is a fake site stealing your password."
        },
        {
          q: "What is Multi-Factor Authentication?",
          a: "Security method requiring two or more verification factors: something you know + have + are.",
          example: "ATM = PIN (know) + debit card (have). Google = password + OTP on phone."
        },
        {
          q: "What is the difference between encryption and hashing?",
          a: "Encryption is reversible (needs key to decrypt). Hashing is one-way — cannot be reversed.",
          example: "Passwords are hashed (bcrypt). Files sent over network are encrypted (AES). Never store passwords encrypted."
        },
        {
          q: "What is a vulnerability vs exploit?",
          a: "Vulnerability = weakness in system. Exploit = code/technique that takes advantage of that weakness.",
          example: "Unpatched Apache server is a vulnerability. Metasploit module targeting it is the exploit."
        },
        {
          q: "What is a brute force attack?",
          a: "Trying every possible password combination until the correct one is found.",
          example: "Tool like Hydra tries 10,000 passwords per second against an SSH login — mitigated by account lockout."
        },
      ],
      Intermediate: [
        {
          q: "What is SQL Injection?",
          a: "Attacker inserts malicious SQL code into input fields to manipulate or dump the database.",
          example: "Username input: admin'-- (comments out password check) — attacker logs in without knowing the password."
        },
        {
          q: "What is XSS (Cross-Site Scripting)?",
          a: "Attacker injects malicious JavaScript into a webpage viewed by other users.",
          example: "Comment box accepts <script>document.cookie</script> — attacker steals session cookies of all visitors."
        },
        {
          q: "What is a Man-in-the-Middle attack?",
          a: "Attacker secretly intercepts and possibly alters communication between two parties.",
          example: "On public WiFi, attacker intercepts your HTTP bank login — captured username and password without you knowing."
        },
        {
          q: "What is SIEM?",
          a: "Security Information and Event Management — collects logs from all systems and uses AI/rules to detect threats.",
          example: "Splunk collects 10 million logs/day, correlates patterns, and alerts when 500 failed logins happen in 1 minute."
        },
        {
          q: "What is penetration testing?",
          a: "Authorized simulated cyberattack on a system to find vulnerabilities before real attackers do.",
          example: "Company hires ethical hacker to try breaking into their network — they find open port 3389 (RDP) exposed."
        },
        {
          q: "What is the OWASP Top 10?",
          a: "List of top 10 most critical web application security risks published by OWASP.",
          example: "Top risks include: Injection, Broken Auth, XSS, Insecure Deserialization, Security Misconfiguration."
        },
      ],
      Advanced: [
        {
          q: "What is Zero Day vulnerability?",
          a: "Unknown vulnerability with no patch available — attacker exploits it before vendor knows it exists.",
          example: "Stuxnet used 4 zero-day vulnerabilities to attack Iran's nuclear centrifuges undetected for years."
        },
        {
          q: "What is threat hunting?",
          a: "Proactive search through networks and data to detect threats that evaded automated security tools.",
          example: "Security analyst manually queries logs looking for rare lateral movement patterns not caught by SIEM rules."
        },
        {
          q: "What is an APT (Advanced Persistent Threat)?",
          a: "Sophisticated, long-term cyberattack by well-funded groups (often nation-states) targeting specific organizations.",
          example: "APT group silently sits in a bank's network for 9 months, mapping systems before stealing millions."
        },
        {
          q: "What is the MITRE ATT&CK Framework?",
          a: "Knowledge base of real-world attacker tactics, techniques and procedures used for threat detection and response.",
          example: "After an incident, use MITRE ATT&CK to map what techniques attacker used — T1059 (Command Scripting) etc."
        },
      ]
    }
  }
};

const levelColors = { Basic: "#4ade80", Intermediate: "#facc15", Advanced: "#f87171" };

export default function App() {
  const [activeTab, setActiveTab] = useState("Network");
  const [activeLevel, setActiveLevel] = useState("Basic");
  const [openQ, setOpenQ] = useState(null);
  const [search, setSearch] = useState("");

  const category = data[activeTab];
  const questions = category.levels[activeLevel] || [];
  const filtered = questions.filter(
    q => q.q.toLowerCase().includes(search.toLowerCase()) || q.a.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div style={{
      minHeight: "100vh",
      background: "#0a0a0f",
      color: "#e2e8f0",
      fontFamily: "'Courier New', monospace",
      padding: "20px 16px"
    }}>
      {/* Header */}
      <div style={{ textAlign: "center", marginBottom: 28 }}>
        <div style={{ fontSize: 11, letterSpacing: 6, color: "#666", marginBottom: 8, textTransform: "uppercase" }}>Interview Prep</div>
        <h1 style={{
          fontSize: 26, fontWeight: 900, margin: 0,
          background: "linear-gradient(90deg, #00d4ff, #ff4d6d, #ffcc00, #ff9900)",
          WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent"
        }}>
          Complete Study Guide
        </h1>
        <p style={{ color: "#555", fontSize: 12, marginTop: 6 }}>Network • Linux • AWS • Cybersecurity</p>
      </div>

      {/* Search */}
      <div style={{ maxWidth: 500, margin: "0 auto 24px" }}>
        <input
          value={search}
          onChange={e => { setSearch(e.target.value); setOpenQ(null); }}
          placeholder="🔍  Search questions..."
          style={{
            width: "100%", padding: "10px 16px", borderRadius: 8,
            background: "#111", border: "1px solid #2a2a3a", color: "#e2e8f0",
            fontSize: 13, outline: "none", boxSizing: "border-box"
          }}
        />
      </div>

      {/* Tabs */}
      <div style={{ display: "flex", gap: 8, justifyContent: "center", flexWrap: "wrap", marginBottom: 20 }}>
        {Object.entries(data).map(([key, val]) => (
          <button key={key} onClick={() => { setActiveTab(key); setActiveLevel("Basic"); setOpenQ(null); setSearch(""); }}
            style={{
              padding: "8px 18px", borderRadius: 20, border: "none", cursor: "pointer",
              fontFamily: "inherit", fontSize: 13, fontWeight: 700, transition: "all 0.2s",
              background: activeTab === key ? val.color : "#1a1a2e",
              color: activeTab === key ? "#000" : "#888",
              boxShadow: activeTab === key ? `0 0 20px ${val.color}55` : "none"
            }}>
            {val.icon} {key}
          </button>
        ))}
      </div>

      {/* Level Selector */}
      {!search && (
        <div style={{ display: "flex", gap: 8, justifyContent: "center", marginBottom: 24 }}>
          {["Basic", "Intermediate", "Advanced"].map(level => (
            <button key={level} onClick={() => { setActiveLevel(level); setOpenQ(null); }}
              style={{
                padding: "6px 16px", borderRadius: 6, border: `1px solid ${levelColors[level]}44`,
                cursor: "pointer", fontFamily: "inherit", fontSize: 12, fontWeight: 600,
                background: activeLevel === level ? levelColors[level] + "22" : "transparent",
                color: activeLevel === level ? levelColors[level] : "#555",
                transition: "all 0.2s"
              }}>
              {level === "Basic" ? "🟢" : level === "Intermediate" ? "🟡" : "🔴"} {level}
            </button>
          ))}
        </div>
      )}

      {/* Stats Bar */}
      <div style={{ textAlign: "center", marginBottom: 16, color: "#444", fontSize: 11, letterSpacing: 2 }}>
        {search ? `${filtered.length} RESULT${filtered.length !== 1 ? "S" : ""} FOUND` : `${filtered.length} QUESTIONS`}
      </div>

      {/* Questions */}
      <div style={{ maxWidth: 700, margin: "0 auto" }}>
        {filtered.map((item, i) => (
          <div key={i} onClick={() => setOpenQ(openQ === i ? null : i)}
            style={{
              marginBottom: 10, borderRadius: 10, overflow: "hidden",
              border: `1px solid ${openQ === i ? category.color + "55" : "#1e1e2e"}`,
              background: openQ === i ? "#0d0d18" : "#111",
              cursor: "pointer", transition: "all 0.25s",
              boxShadow: openQ === i ? `0 0 20px ${category.color}22` : "none"
            }}>
            <div style={{ padding: "14px 16px", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
              <div style={{ display: "flex", alignItems: "center", gap: 10, flex: 1 }}>
                <span style={{
                  minWidth: 26, height: 26, borderRadius: "50%",
                  background: category.color + "22", color: category.color,
                  display: "flex", alignItems: "center", justifyContent: "center",
                  fontSize: 11, fontWeight: 800
                }}>{i + 1}</span>
                <span style={{ fontSize: 13, fontWeight: 600, color: "#ccc" }}>{item.q}</span>
              </div>
              <span style={{ color: category.color, fontSize: 18, marginLeft: 10 }}>{openQ === i ? "▲" : "▼"}</span>
            </div>

            {openQ === i && (
              <div style={{ padding: "0 16px 16px", borderTop: `1px solid #1e1e2e` }}>
                <div style={{
                  background: "#0a0a14", borderRadius: 8, padding: "12px 14px",
                  marginTop: 12, borderLeft: `3px solid ${category.color}`
                }}>
                  <div style={{ fontSize: 11, color: category.color, marginBottom: 6, letterSpacing: 2 }}>ANSWER</div>
                  <div style={{ fontSize: 13, color: "#ddd", lineHeight: 1.7 }}>{item.a}</div>
                </div>
                <div style={{
                  background: "#0f0f1a", borderRadius: 8, padding: "12px 14px",
                  marginTop: 10, borderLeft: "3px solid #555"
                }}>
                  <div style={{ fontSize: 11, color: "#888", marginBottom: 6, letterSpacing: 2 }}>💡 EXAMPLE</div>
                  <div style={{ fontSize: 12, color: "#aaa", lineHeight: 1.7, fontStyle: "italic" }}>{item.example}</div>
                </div>
              </div>
            )}
          </div>
        ))}

        {filtered.length === 0 && (
          <div style={{ textAlign: "center", padding: 40, color: "#333" }}>
            No questions found for "{search}"
          </div>
        )}
      </div>

      {/* Footer */}
      <div style={{ textAlign: "center", marginTop: 40, color: "#2a2a3a", fontSize: 11, letterSpacing: 3 }}>
        BASICS → INTERMEDIATE → ADVANCED • ALL THE BEST 🚀
      </div>
    </div>
  );
}
