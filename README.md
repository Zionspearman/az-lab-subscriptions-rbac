# Manage Subscriptions and RBAC in Azure

This repository supports my walkthrough video on managing Azure subscriptions and implementing role-based access control (RBAC).  
📺 [Watch the video on YouTube](https://youtu.be/Lc2RjXtvzx4?si=ObnuSO1S2MZhUETf)

---

## 🔍 Lab Overview

In this lab, you’ll learn how to:
- Organize Azure subscriptions using Management Groups
- Assign built-in roles like Virtual Machine Contributor
- Create a custom RBAC role using JSON configuration
- Monitor role assignments through the Activity Log

These tasks are fundamental for implementing governance, security, and access control in enterprise Azure environments.

---

## 🛠️ Key Tasks

### ✅ Task 1: Implement Management Groups
- Create a management group (`az104-mg1`)
- Understand the hierarchy including the Tenant Root Group

### ✅ Task 2: Assign a Built-In Role
- Assign the **Virtual Machine Contributor** role to a Help Desk group at the management group level

### ✅ Task 3: Create a Custom Role
- Clone the **Support Request Contributor** role
- Exclude the `Microsoft.Support/register/action` permission
- Assign the new **Custom Support Request** role

### ✅ Task 4: Monitor Role Assignments
- Use the **Activity Log** to audit role assignment changes

---

## 📁 Files (Optional to Add)
- `custom-support-role.json`: JSON definition of the custom RBAC role
- `lab-guide.md`: Detailed task steps
- `screenshots/`: Visual references from the Azure Portal

---

## 🔗 Learn More
- [RBAC Overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Create Custom Roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Azure Management Groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)

---

## 🧵 Tags
`#Azure` `#RBAC` `#ManagementGroups` `#CloudGovernance` `#AZ104` `#AzureLabs`

---

**Created by:** [Your Name or Channel Name]  
Use this repo to follow along with the video or build your own governance practice lab.
