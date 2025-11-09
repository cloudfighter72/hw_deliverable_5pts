AWS
-----

Security Groups:

- Build a Security Group (Ports 22 and 80)
- Name: wolfpack-wednesday
- Description: wolfpack-wednesday
- VPC: Leave default

Inbound Rules
- Add Rule
- Type: SSH | Protocol: TCP | Port Range: 22 | Source Type: Anywhere IPv4 | Source: (Default 0.0.0.0) | Description: SSH
- Add Rule
- Type: HTTP | Protocol: TCP | Port Range: 80 | Source Type: Anywhere IPv4 | Source: (Default 0.0.0.0) | Description: HTTP

Outbound Rules
- SKIP OUTBOUND RULES!!!! GO AROUND THEM OR SUFFER THE WRATH OF CHEWBACCA!!!!

Tags
- Key: Name
- Value: wolfpack-wednesday


- Build an EC2 Instance (Amazon Linux based 2023)
- Click the orange button "Launch instance"
- Name: wolfpack-wednesday

Applications and OS Images (Amazon Machine Image)
- Click the "Quick Start" tab
- Ensure "Amazon Linux" icon is selected
- Amazon Machine Image: "Amazon Linux 2023 kernel-6.1 AMI" (default)
- Description: Leave as default
- Instance Type: t3.micro

Key pair (login)
- Click "Create new key pair"
- Key pair name: same as EC2 name
- Key pair type: RSA (leave as default)
- Private key file format: .pem (leave as default)
- Click orange button (Create key pair)
- Save your key pair in your DOWNLOADS folder on your computer

Network Settings:
- Network: leave as default
- Subnet: leave as default
- Auto-assign public IP: should be defaulted as "Enable"

Firewall Security groups: 
- Click "Select existing security group"
- Scroll down and click on "wolfpack-wednesday"

Configure storage: leave as default

Advanced details:
- Scroll all the way down to user data (optional)
- (SKIP EVERYTHING BEFORE IT)
- Access the MookieWAF EC2script via GitHub: https://github.com/MookieWAF/bmc4/blob/main/ec2scrpit
- Click the two boxes in the top right corner labeled as "Copy Raw File"
- Look for the pop up box that indicated it was "Copied"
- Go back to your EC2 Instance user data block and paste your script (Ensure the entire script was pasted correctly).
- PRAY TO CHEWBACCA BEFORE YOU LAUNCH INSTANCE!!!
- Click the orange button and Launch Instance at the bottom of the page.

Copy and Paste Public DNS
- In the green banner click the Instance ID number (labeled as i-xxxxxxxxxx)
- On the right hand side click the two boxes underneath the "Public DNS" section. Ensure it says "Public DNS copied"
- Open a new tab on your web browser and type "http://<paste public DNS here> and press ENTER.
- Verify your AWS Instance Details script loads properly. If yes, proceed on.

Teardown
- Go to your EC2 Instance. Go to Action and click "Terminate Instance.
- Go to your Security Group, click the Action button at the top and click "Delete Security Group"
- Praise Chewbacca and Get this Money