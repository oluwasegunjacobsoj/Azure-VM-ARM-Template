How I created a Virtual Machine (Infrastructure as a Code) through ARM Template

1.
I used the search bar – to look for ‘Create custom deployment’ - I created a Custom deployment, by first going to the top search bar to look for "deploy a custom template" And I clicked upon the "Edit template". I am using Azure Resource Manager template, (ARM) a json format, to entirely provision the IAC service, I encountered a challenge because I am using the free for 12 months plan, since my free 200 credit has expired.
Thus I contacted the Azure Engineering team to adjust my quota to New Limit of “2”, so that I can be able to create a live VM to host my Infrastructure as a service, along with other four services which makes it to be five.
After a few hours I got emailed, that my Quota has been adjusted, so I simply went back to my “Custom Deployment” page, and I adjusted the ARM code to fit in my new B2pts Series - Standard B2pts_v2, which has a free monthly 750 hours for 12 months, and since every month has 744hours, I can be safe when I host my resource group that contains the provisioned IAC

Earlier, while making this I created a resource group which was half way created, because I got stuck waiting to adjust my quota, and I had created some services, like a virtual machine, and a public ip address. Now, due to Azure policy on leaving a public ip address idle, without it being properly attached to a virtual machine, I was charged for up to $0.50, and thankfully I created in my cost analysis a alert to alert when my spending is above $0.50, that was how I got the email notification for my debit.
So I quickly went ahead to delete the resource group, before the billing got higher – this has been a great lesson to me and a wake up call to close or delete any resource group that I notice might bill me out of pocket.
The code for the ARM template will be uploaded separately in the folder for the materials used


2. 
Next I clicked on “Save” – After clicking 'Save' - I go back to the 'Basics' page - I found my Template has 5 resources and I could go on to 'Edit template' or 'Edit parameters'

Under the Project details
I went ahead to select the subscription to manage deployed resources and costs.
Subscription - Azure subscription 1
Resource group - create new (I had to create a new one with the name - rg-iac-vm-eastus because earlier, I created one with a name region in West US, however during the process for provisioning my adjusted quota, I picked my region for East US, so this time around, I could not pick the old resource group because I was unable to select a different region - (US) East US.

Next, upon completion - I added my instance details 
Region - (US) East US
Admin Username - Oluwasegun
Admin Password -

Vm Size - 1x Standard B2pts v2
2 vcpus, 1 GB memory

Location - [resourceGroup().location]


3. Next, I clicked on 'Next' which took me to the 'Terms' page, and I basically gave me instructions ahead, that by clicking "Create", I (a) agree to the applicable legal terms associated with the offering
(b) authorize Microsoft to charge or bill my current payment method for the fees associated the offering(s), including applicable taxed, with the same billing frequency as my Azure subscription, until I discontinue use of the offering(s); and (c) agree that, if the deployment involves 3rd party offerings, Microsoft may share my contact information and other details of such deployment with the publisher of that offering.

Miscrosoft assumes no responsibility for any actions performed by third-party templates and does not provide rights for third-party products or services. See the Azure Marketplace Terms for additional terms.

Deploying this template will create one or more Azure resources or Marketplace offerings. You acknowledge that you are responsible for reviewing the applicable pricing and legal terms associated with all resources and offerings deployed as part of this template. Prices and associated legal terms for any Marketplace offerings can be found in the Azure Marketplace; both are subject to change at any time prior to deployment.

Neither subscription credits nor monetary commitment funds may be used to purchase non-Microsoft offerings. These purchases are billed separately.

If any Microsoft products are included in a Marketplace offering (e.g. Windows Server or SQL Server), such products are licensed by Microsoft and not by any third party.

Basics

Subscription - Azure subscription 1
Resource group - rg-iac-vm-eastus
Region - East US
Admin Username - Oluwasegun
Admin Password - *****************
Vm Size - Standard_B2pts_v2
Location - [resourceGroup().location]

4. Finally, I hit 'Create' and I go a green error-free feedback, with Microsoft.Template-20260625234829 | Overview
Deployment

Deployment is in progress

Deployment name : Microsoft.Template-20260625234829
Subscription: Azure subscription 1
Resource group: rg-iac-vm-eastus
Start time: 6/25/2026, 11:48:33 PM
Correlation ID: a0deb880-9fd3-4be6-aa14-5b8b7a4f23d5

Deployment details

Resource
learn-iac-vm
Type
Microsoft.Compute/virtualMach
Status
Created
Operation details
Operation details

learn-iac-nic
Microsoft.Network/networkinter
OK
Operation details

learn-iac-pip
Public IP address
OK
Operation details

learn-iac-vnet
Virtual network
OK
Operation details

learn-iac-nsg
Network security group
OK
Operation details


Additionally - There is a advert on the right hand side for Microsoft Defender for Cloud
Secure your apps and infrastructure - Go to Microsoft Defender for Cloud >

Free Microsoft tutorials
Start learning today >

Work with an expert
Azure experts are service provider partners who can help manage your assets on Azure and be your first line of support.
Find an Azure expert >


5. In summary using AI summary for my walkthrough because, I used AI to support my walkthrough, and it also give a general summary of my achievements thus far, (source = Gemini AI)

Overcoming Quota Constraints: Documenting how I encountered a QuotaExceeded error for standardBasv2Family in West US 2, researched architecture options, shifted to an ARM platform (Bpsv2), and opened a formal support ticket to unlock a new region.

Proactive Budget Auditing: How my custom Free-Tier-Protection budget successfully caught an unattached, static public IP charge at exactly $0.50, and how I tracked it down using Cost Analysis before deleting the stale resource group.

Infrastructure as Code Optimization: How I modified my JSON template variables on the fly to swap processor families from AMD x86-64 over to Ampere Altra ARM64, including changing the underlying Ubuntu SKU to server-arm64.




6. I went to my Resource group - rg-iac-vm-eastus, I click on my Virtual Machine resource inside the list, and on the VM's overview page, I look on the right side for the Public IP address and copy that number down



7. I perform ssh into my Virtual Machine by using my user name and ssh oluwasegun@my_public_ip_address

SSH means secure shell

I got this feedback -
The authenticity of host '20.85.211.6 (20.85.211.6)' can't be established.
ED25519 key fingerprint is SHA256: 4WjjeQW4QMIVcW/627pnfy3JoB4T/4CpX4hg0qvF/lo.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
So, I selected yes

Warning: Permanently added '20.85.211.6' (ED25519) to the list of known hosts.
Connection closed by 20.85.211.6 port 22

PS C:\Users\HP> ssh oluwasegun@20.85.211.6
oluwasegun@20.85.211.6's password:


8. Upon typing in my password: I got the following message::

Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 6.17.0-1018-azure aarch64)
·	Documentation: https://help.ubuntu.com
·	Management: https://landscape.canonical.com
·	Support: https://ubuntu.com/pro
System information as of Fri Jun 26 12:07:39 UTC 2026

System load: 0.08
Usage of /: 3.2% of 60.95GB
Memory usage: 27%
Swap usage: 0%
Processes: 118
Users logged in: 0
IPv4 address for eth0: 10.0.1.4

·	Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s just raised the bar for easy, resilient and secure K8s cluster deployment.
https://ubuntu.com/engage/secure-kubernetes-at-the-edge

Expanded Security Maintenance for Applications is not enabled.

36 updates can be applied immediately
30 of these updates are standard security updates
To see the additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

The programs included with the Ubuntu system are free software; the exact distribution terms for each program are described in the individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by applicable law.

To run a command as administrator (user "root"), use "sudo <commad>".
See "man sudo_root" for details.

oluwasegun@learn-iac-vm: ~$

9. So I typed uname -a
Response:
Linux learn-iac-vm 6.17.0-1018-azure #18~24.04.1-Ubuntu SMP Thu May 28 16:41:33 UTC 2026
aarch64 aarch64 aarch64 GNU/Linux



Overview
This project introduces infrastructure as Code(IaC) within the Microsoft Azure ecosystem using Azure Resource Manager (ARM) templates. Learners will move away from manual, error-prone graphical interface provisioning toward defining infrastructure through declarative JSON configuration files. The project focuses on deploying a Virtual Machine (VM) and its associated networking components, providing hands-on experience in cloud automation, consistency, and professional DevOps workflows.

Project Goals
* Understand the structure of ARM templates, including parameters, variables, resources, and outputs.
* Master the concept of declarative infrastructure to ensure consistent and repeatable deployments.
* Learn to parameterize templates to achieve environment reproducibility and scalability.
* Gain proficiency in using command-line tools like the Azure CLI for cloud resource management.
* Develop troubleshooting skills by interpreting deployment validation errors and managing resource dependencies.
* Implement security best practices, including Network Security Groups(NSGs) and secure authentication methods.

Tasks
1 **Define the ARM Template Structure:** Create a JSON-based ARM template containing the core sections: parameters, variables, resources, and outputs.
2. **Configure Compute Resources:** Define a Virtual Machine resource within the template, specifying the operating system, VM size, disk types, and authentication credentials.
3. **Define Networking Infrastructure:** Configure necessary supporting resources including a Virtual Network (VNet), subnets, Network Interfaces (NIC), and Public IP addresses.
4. **Implement Parameterization:** Replace hardcoded values with parameters to allow for dynamic inputs such as VM name, location, and admin credentials,
5. **Manage Resource Dependencies:** Use dependency attributes to ensure resources are created in the correct order (e.g., ensuring a NIC exists before the VM).
6. **Apply Security Controls:** Integrate a Network Security Group (NSG) to manage inbound/outbound traffic and configure SSH keys or password-based authentication.
7 **Execute Deployment:** Use the Azure CLI ('az deployment group create') or the Azure Portal to deploy the template into a resource group.

8. **Troubleshoot and Validate:** Resolve any syntax or configuration errors identified during the validation phase and verify the successful deployment by connecting to the VM via the public IP.

Submission
GitHub public repository containing:
1. **ARM Template Files:** Submit the final JSON template and a separate parameters file(if used).
2. **Deployment Documentation:** Provide a brief document or README detailing the Azure CLI commands used to execute the deployment.
3. **Verification Proof:** Submit screenshots or logs showing a successful deployment status and proof of connectivity to the provisioned Virtual Machine.
4. **Output Log:** A copy of the deployment outputs, such as the generated Public IP addresses and Resource IDs.


The hierarchy of how my infrastructure depends on itself:

Level 1: The Foundation -> Virtual Network (VNet) & Public IP (PIP) & NSG

Level 2: The Connector -> Network Interface Card (NIC) (Needs VNet, PIP, and NSG to plug into!)

Level 3: The Engine -> Virtual Machine (VM) (Needs the NIC to talk to the world!)


The NIC resource block has a line saying:

"dependsOn": [
	"[resourceId('Microsoft.Network/virtualNetworks', parameters('vnetName'))]",
	"[resourceId('Microsoft.Network/publicIPAddresses', parameters('publicIpName'))]"
]
This forces Azure to wait until the VNet and Public IP are fully live before it tries to build the NIC

2. The Virtual Machine resource block has a line saying;

"dependsOn": [
	"[resourceId('Microsoft.Network/networkInterfaces', parameters('nickname'))]"
]

