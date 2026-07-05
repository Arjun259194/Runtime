<%*
const name = await tp.system.prompt("Business Name")
const industry = await tp.system.prompt("Industry")
const city = await tp.system.prompt("City")
const owner = await tp.system.prompt("Owner / Contact Person")
const website = await tp.system.prompt("Website (optional)")
const instagram = await tp.system.prompt("Instagram (optional)")
const phone = await tp.system.prompt("Phone (optional)")
const priority = await tp.system.suggester(
    ["High", "Medium", "Low"],
    ["High", "Medium", "Low"]
)

await tp.file.rename(name)
_%>
---
type: business
status: prospect
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>

industry: "<% industry %>"
priority: "<% priority %>"
city: "<% city %>"
owner: "<% owner %>"
website: "<% website %>"
instagram: "<% instagram %>"
phone: "<% phone %>"
---

# <% name %>

> One sentence describing the business.

---

## 📍 Overview

**Industry:** <% industry %>  
**Location:** <% city %>  
**Owner:** <% owner %>  
**Phone:** <% phone %>  
**Website:** <% website %>  
**Instagram:** <% instagram %>

---

## 🎯 Business

**Primary Service:**

**Target Audience:**

**USP (Why customers choose them?):**

---

## 📢 Digital Presence

- [ ] Website
- [ ] Google Business Profile
- [ ] Instagram
- [ ] Facebook
- [ ] YouTube
- [ ] LinkedIn
- [ ] WhatsApp Business

---

## 💼 Services We Can Offer

- [ ] Website
- [ ] Branding
- [ ] Social Media Management
- [ ] Performance Marketing
- [ ] SEO
- [ ] Software Development
- [ ] Automation
- [ ] AI Integration

---

## 🚀 Opportunity Assessment

**Priority:** <% priority %>

**Biggest Problem:**

**Quick Win:**

**Estimated Project Value:**

**Next Action:**

---

## 📝 Meeting Notes

### First Impression

### Pain Points

### Proposed Solution

### Follow-up

---

## 📝 General Notes

```
```