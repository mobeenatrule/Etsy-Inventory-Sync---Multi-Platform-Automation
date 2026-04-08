# Etsy Inventory Sync - Multi-Platform Automation

This project automates Etsy inventory management using Make.com with custom webhooks, conditional logic, code execution, and Monday.com synchronization.

It ensures inventory accuracy across platforms by automatically updating Etsy listings based on external triggers.

---

## 🚀 Overview

This automation processes inventory updates through multiple validation steps:

- Custom webhook receives inventory changes
- Conditional filters check listing and inventory status
- Etsy API retrieves current listing data
- Variables store inventory values
- Custom code executes business logic
- Monday.com searches for existing items
- Router directs based on conditions
- Etsy updates listing inventory

---

## ⚙️ How It Works

1. Custom webhook triggers from external inventory source
2. Pass if Listing filter validates listing ID
3. Pass if Inventory filter validates stock levels
4. Etsy gets current listing details
5. Set variable stores inventory data
6. Make Code runs custom JavaScript/Python logic
7. Monday.com searches for matching board item
8. Router branches based on search result
9. Etsy updates listing inventory with new values

---

## 🛠️ Tools Used

- Make.com
- Etsy
- Monday.com
- Webhooks
- Router
- Make Code (JavaScript/Python)
- Set Variable Module
- Filter Modules

---

## 📋 Modules Used

| Module | Service | Action |
|--------|---------|--------|
| Webhooks | Make.com | Custom webhook (Trigger) |
| Pass if Listing | Make.com | Conditional filter |
| Pass if Inventory | Make.com | Conditional filter |
| Etsy | Etsy | Get a Listing |
| Tools | Make.com | Set variable |
| Make Code | Make.com | Run code |
| Monday.com | Monday.com | Search Items by Column Values |
| Router | Make.com | Conditional branching |
| Etsy (legacy) | Etsy | Update a Listing Inventory |

---

## 🔥 Key Features

- Real-time inventory sync
- Dual conditional filtering
- Custom code execution for complex logic
- Monday.com integration for tracking
- Etsy API direct updates
- Multi-route processing
- Inventory validation before update

---

## 📸 Scenario Diagram

<img width="1399" height="539" alt="image" src="https://github.com/user-attachments/assets/4fe201fb-1b93-4d3e-a0a3-cb97376204e7" />


*Complete workflow showing Webhook → Filters → Etsy → Monday.com → Inventory Update*

---

## 💻 Make Code Example

```javascript
// Example code running in Make Code module
// Processes inventory data before updating Etsy

let currentStock = input.variables.currentInventory;
let newStock = input.webhook.newStock;
let adjustment = newStock - currentStock;

if (adjustment > 0) {
    output.action = "increase";
    output.newQuantity = newStock;
    output.log = `Added ${adjustment} units`;
} else if (adjustment < 0) {
    output.action = "decrease";
    output.newQuantity = newStock;
    output.log = `Removed ${Math.abs(adjustment)} units`;
} else {
    output.action = "no_change";
    output.newQuantity = currentStock;
    output.log = "No inventory change needed";
}

return output;
