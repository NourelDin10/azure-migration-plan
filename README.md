# Azure Migration Plan

## **Task: Replicate Infrastructure on Azure + Migrate Database & Application Assets**

This document outlines a **professional, detailed migration plan** to move the infrastructure from AWS (or current cloud) to a **new Azure account**, replicating the resources from **Task Groups A & B**, while ensuring:

* Minimal downtime
* Fast execution
* Secure & consistent data migration

---

## ✅ **1. Assess Current Infrastructure**

Before migrating, gather full details of the existing environment:

### **Compute Instances:**

* Backend machine (1 vCPU, 1GB RAM, 8GB disk)
* Frontend machine (1 vCPU, 1GB RAM, 8GB disk)
* Ubuntu 22.04 for both
* Public IP assigned

### **Database:**

* MySQL Community 8 (AWS RDS or equivalent)
* Private (no public exposure)

### **CI/CD Pipelines:**

* GitHub Actions for:

  * Frontend auto-deploy via Docker Compose (Uptime Kuma)
  * Laravel auto-deploy + migrations (SSH)

### **Monitoring:**

* CPU alerting at >50% to email

---

## ✅ **2. Design Equivalent Azure Architecture**

Map every component to its Azure counterpart:

| Current Component     | Azure Equivalent                         |
| --------------------- | ---------------------------------------- |
| EC2 Frontend VM       | Azure VM (B1s, Ubuntu 22.04)             |
| EC2 Backend VM        | Azure VM (B1s, Ubuntu 22.04)             |
| RDS MySQL             | Azure Database for MySQL Flexible Server |
| Security Groups       | NSGs (Network Security Groups)           |
| VPC                   | Virtual Network (VNet)                   |
| Subnets               | Azure Subnets                            |
| Public IPs            | Azure Public IP Resources                |
| CloudWatch CPU Alerts | Azure Monitor Alerts                     |

---

## ✅ **3. Build Azure Infrastructure (Terraform Recommended)**

Use Terraform to replicate the infra:

### Steps:

1. Create a new Azure Resource Group
2. Create a VNet + subnets
3. Deploy:

   * Frontend VM
   * Backend VM
4. Add NSGs with required inbound rules (HTTP/HTTPS/SSH)
5. Deploy Azure MySQL Flexible Server in a private subnet
6. Generate Public IPs + NICs for VMs
7. Attach disks/storage

This ensures infrastructure-as-code, easy rollback, and reproducibility.

---

## ✅ **4. Migration Strategy with Minimal Downtime**

### **A. Database Migration** (Critical part)

Use one of the following methods:

#### **Method 1: mysqldump (Best all-around, low-risk)**

1. Put app in maintenance mode
2. Create a dump:

   ```bash
   mysqldump -u admin -p --all-databases > db.sql
   ```
3. Upload dump to Azure VM
4. Import to Azure MySQL:

   ```bash
   mysql -u admin -p < db.sql
   ```
5. Update `.env` with the new DB connection
6. Test before going live

#### **Method 2: Azure DMS (near-zero downtime)**

* Use **Azure Database Migration Service** to sync RDS → Azure MySQL
* Minimal downtime (few seconds)

---

### **B. Migrate Application Assets (Images, PDFs, etc.)**

Depending on storage type:

#### If stored on the server:

* Sync with rsync:

  ```bash
  rsync -avz /var/www/app/storage ubuntu@azurevm:/var/www/app/storage
  ```

#### If stored on S3:

* Create Azure Storage Account + Container
* Sync using **azcopy**:

  ```bash
  azcopy copy "s3://bucket/*" "https://azure.blob.core.windows.net/container" --recursive
  ```
* Update application filesystem configuration

---

## ✅ **5. Recreate CI/CD Pipelines on Azure**

### **GitHub Actions – Frontend**

* Replace AWS server IP with Azure VM IP
* Keep Docker Compose Uptime Kuma deployment

### **GitHub Actions – Laravel Backend**

* Update SSH host to Azure VM
* Ensure:

  * `git pull`
  * `composer install`
  * `php artisan migrate`

---

## ✅ **6. Configure Monitoring & Alerts on Azure**

Use **Azure Monitor**:

### Create CPU Alert Rule:

* Metric: **Percentage CPU**
* Condition: **Greater than 50%**
* Action Group: **Email Notification**
* Attach alert to both VMs

---

## ✅ **7. Testing Phase (Before Switching Production)**

### Checklist:

* Backend APIs reachable
* Frontend reachable
* App correctly connected to Azure DB
* All images & assets loading
* CI/CD deploying successfully
* CPU alerts functional

Perform manual smoke testing + automated tests if available.

---

## ✅ **8. Final Cutover (Downtime < 5 minutes)**

1. Stop traffic to old environment (maintenance mode)
2. Final DB sync (if using DMS)
3. Switch DNS Records (A / CNAME) to new Azure IPs
4. Remove maintenance mode
5. Monitor logs & performance

---

## ✅ **9. Post-Migration Cleanup**

* Remove old resources if everything works
* Ensure backups on Azure
* Document new architecture

---

## 📌 **Summary**

This plan ensures:

* Safe & fast migration
* Almost zero downtime
* Same infrastructure recreated on Azure
* Full CI/CD + monitoring replicated
* Secure DB and asset migration

If you want, I can also:

* Build Terraform code for Azure
* Create the CI/CD YAML files
* Add diagrams to the README
* Make this repo fully ready for submission
