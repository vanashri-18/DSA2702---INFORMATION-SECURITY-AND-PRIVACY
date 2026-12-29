controls = {
    "Phishing":   {"Preventive": "E-mail filtering and user training",
                   "Detective": "Report-phishing button and mail log review",
                   "Corrective": "Reset credentials and revoke sessions"},
    "Ransomware": {"Preventive": "Patching and application allow-listing",
                   "Detective": "Endpoint detection and response (EDR)",
                   "Corrective": "Restore from offline backups"},
    "SQL injection": {"Preventive": "Parameterised queries and input validation",
                      "Detective": "Web application firewall alerts",
                      "Corrective": "Patch code and rotate database credentials"},
    "Insider threat": {"Preventive": "Least privilege and separation of duties",
                       "Detective": "User activity monitoring",
                       "Corrective": "Disciplinary action and access revocation"},
}

identified = ["Ransomware", "Phishing", "Zero-day exploit"]

for threat in identified:
    print(f"Threat: {threat}")
    if threat in controls:
        for kind, ctrl in controls[threat].items():
            print(f"   {kind:<11}: {ctrl}")
    else:
        print("   No controls on file - perform manual analysis")
