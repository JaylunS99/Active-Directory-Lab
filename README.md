# Active-Directory-Lab
This lab demonstrates the creation of an AD lab, and the creation of OUs, Groups, and Users in the directory.

## Step 1: Virtual Machine Creation

I decided to use Hyper-V to create the virtual machine that will serve as my domain controller for this AD homelab. I chose Hyper-V since it lets me create my own lab environment where I can practice and change different configurations without affecting my main host operating system.

<img width="722" height="687" alt="image" src="https://github.com/user-attachments/assets/dcc64ec5-5138-48cf-a2c2-cd23dd83b755" />

## Step 2: Windows Server Installation

After creating the virtual machine, I installed Windows Server 2025 Standard Evaluation. This server is going to be used to host AD DS and will be the domain controller for my environment.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/3455957d-9435-40af-ac9a-6949a428d5cb" />

## Step 3: Windows Server Configuration

Before installing AD, I renamed the server to DC1 to make it easier to identify in my lab environment. Following this, I restarted the lab to apply the changes.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/dfb49e5e-f523-475a-8a20-e441a309c8a9" />

## Step 4: Active Directory Installation and Configuration

I installed the AD DS role using the Add Roles and Features Wizard in Sever Manager. After the installation was completed, I promoted the server to a domain controller and created a new forest in the domain named JayDirectory.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/b941cd9c-0d9e-404b-9ce1-74ed28057a28" />

## Step 6: Creating Organizational Units(OUs)

Using Active Directory Users and Computers, I created four OUs to replicate an enterprise environment consisting of:

- Managers
- HR
- Employees
- IT

The purpose of using these different OUs is to organize user accounts based on their department and role. This allows for granular control over different permissions and group policies for each specific OU.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/7442f4c5-8ef3-4f25-99f2-8c51c3a40a54" />


## Step 6: Creating and Managing Groups

Using Active Directory Users and Computers, I created a Global Security Group within each of my four OUs.

- Managers SG
- HR SG
- Employees SG
- IT SG

I chose these specific security groups to make permission management easier. Instead of assigning permissions to each user individually, administrators can assign permissions to a security group and add users to the appropriate group based on their role within the organization. I chose the Global group scope because all users in my lab environment belong to the same domain. I also verified the creation of all four groups using the advanced search feature by filtering for group names ending in "SG".

<img width="517" height="513" alt="image" src="https://github.com/user-attachments/assets/8b4f7909-17f1-47ae-a647-52e38a898189" />
<img width="400" height="455" alt="image" src="https://github.com/user-attachments/assets/8cc9df2d-78d2-4cfe-baf8-b95203d626b2" />


## Step 7: Creating User Accounts and Assigning Group Memberships

Using Active Directory Users and Computers , I created four user accounts, one within each of my organizational units. After creating the accounts, I assigned each user to their corresponding security group using the Members tab within the group's properties. These steps were done in order to replicate the employee onboarding process in an IT environment and demonstrate how administrators can organize user accounts and manage access to resources based on an employee's role within an organization.

<img width="517" height="513" alt="image" src="https://github.com/user-attachments/assets/d306bb29-cf54-4539-9a11-b167b5b666df" />
<img width="411" height="538" alt="image" src="https://github.com/user-attachments/assets/bcc3b62a-ec19-452a-945e-e4bf2ef39fab" />


## Step 8: Domain Join and User Authentication

I created a Windows 11 virtual machine in Hyper-V to serve as a client workstation within my AD lab. I also created an internal virtual switch and configured static IP addresses on both the domain controller and client workstation to allow communication between the devices. I configured the client's DNS settings to point to the domain controller and used the "ping" and "nslookup" commands to verify network connectivity and DNS resolution before joining the device to the JayDirectory.local domain. After successfully joining the domain, I logged in using one of the user accounts previously created in Active Directory. I used the "whoami" and "echo %logonserver%" commands to verify the domain user account and authenticating domain controller. This demonstrates my ability to configure network settings, join workstations to an Active Directory domain, and verify successful user authentication.

<img width="1024" height="796" alt="image" src="https://github.com/user-attachments/assets/65b6bcb9-02ac-4386-891c-42ed682e786e" />
<img width="1028" height="868" alt="image" src="https://github.com/user-attachments/assets/40ed9922-1e64-4a32-9f66-41bb2d6915b3" />


## Conclusion

Throughout this lab, I gained hands-on experience with configuring and managing an Active Directory environment using Windows Server and Hyper-V. This included configuring a domain controller, managing organizational units, creating user accounts and security groups, configuring network and DNS settings, and joining a Windows workstation to the domain. I was also able to verify successful communication between the devices and authenticate using a domain user account. This lab allowed me to further develop my understanding of Active Directory and how it is used to manage users and computers within an organization.
