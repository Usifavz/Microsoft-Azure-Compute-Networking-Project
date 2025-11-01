## **Overview**

This project explores key Azure services, focusing on **Virtual Machines (VMs)**, **Virtual Networks (VNets)**, **Snapshots**, **Load Balancers**, and **Dashboard Monitoring**.  
It demonstrates how to deploy scalable, fault-tolerant, and well-monitored infrastructure using Microsoft Azure.

---

## **Steps Followed**

### **1. Create a Virtual Machine**
- Created a new Ubuntu VM named `student-vm` in the **StudentRG** resource group.  
- Configured SSH (port 22) and HTTP (port 80) for remote access and web traffic.  
- Assigned a **public IP** and verified successful deployment by visiting the public IP address in the browser — the Nginx/Apache default page loaded successfully.

### **2. Create a Snapshot and Custom Image**
- Opened the VM → **Disks → Create snapshot**.  
- Named the snapshot `student-vm-snapshot`.  
- From the snapshot, created a **custom image** under Azure Compute Gallery (`studentgallery`).  
- Deployed a new VM (`student-vm-2`) from the image — verified that Nginx was already configured, showing the reusability of the image.

** Why snapshots/images are useful:**
- **Snapshots** capture the exact state of a disk — useful for backup or quick recovery.  
- **Images** allow you to deploy multiple identical VMs, saving setup time and ensuring consistency across environments.

---

### **3. Create a Virtual Network (VNet)**
- Created a VNet named `student-vnet`.  
- Added two subnets:
  - `public-subnet` – connected to web-facing VMs.
  - `private-subnet` – reserved for backend services.  
- Configured **Network Security Groups (NSGs):**
  - Allowed HTTP (80) and HTTPS (443) on the public subnet.
  - Allowed SSH (22) only from my IP address.
  - Blocked all inbound access on the private subnet.

** Public vs. Private Subnets:**
- **Public subnet:** Has a public IP; resources can be accessed from the internet.
- **Private subnet:** No public IP; used for internal communication and backend workloads.

---

### **4. Configure a Load Balancer**
- Created a **Standard Public Load Balancer** named `StudentLB` in the same region.  
- Added a **frontend IP configuration** (`student-lb-pip`).  
- Created a **backend pool** and attached two VMs — `student-vm` and `student-vm-2`.  
- Added a **health probe** on port 80 to check web server health.  
- Configured a **load balancing rule** to distribute traffic between both VMs.

** Reflection on Load Balancer Reliability:**
- The Load Balancer increased **availability** by distributing requests across multiple VMs.  
- If one VM fails or goes offline, traffic automatically reroutes to the healthy instance.  
- Improves fault tolerance and scalability for production-grade deployments.

---

### **5. Customize the Azure Dashboard**
- Opened the **Azure Dashboard** and selected “Edit.”  
- Added monitoring tiles for:
  - **VM CPU usage** (Percentage CPU – Average).  
  - **Network traffic** (Network In Total / Network Out Total – Sum).  
  - **Resource cost** (Cost analysis – Actual cost).  
- Saved and pinned each metric to “My Dashboard.”  
- Final layout displayed resource health, cost, and performance in one view.

---

## **Key Learnings**
- Gained practical understanding of Azure compute and networking services.  
- Learned to manage scalability through load balancing.  
- Understood the difference between public/private subnets and when to use them.  
- Learned to monitor resource performance and spending efficiently from the dashboard.

---
