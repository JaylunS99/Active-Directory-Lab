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
