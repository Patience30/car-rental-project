# car-rental-project
Car Rental Application Project Documentation
# Car Rental Project — PERT Chart

This PERT chart shows task dependencies for the Car Rental project.

```mermaid
graph LR
  start((Start)) --> RA[Requirement Analysis\n(2 weeks)]
  RA --> SD[System Design\n(2 weeks)]
  SD --> DEV[Development\n(5 weeks)]
  DEV --> TEST[Testing\n(3 weeks)]
  TEST --> DOC[Documentation & Review\n(2 weeks)]
  DOC --> end((End))

  classDef task fill:#f3f4f6,stroke:#333,stroke-width:1px;
  class RA,SD,DEV,TEST,DOC task;


**Explanation:**
- `graph LR` → draws a **Left-to-Right flowchart**.  
- `RA[Requirement Analysis\n(2 weeks)]` → a box labeled with the task and duration.  
- Arrows (`-->`) show **dependencies**.  
- `start((Start))` and `end((End))` → start/end nodes with circular shape.  

---

# **Step 5: Commit Your Changes**
1. Scroll down to **Commit changes**.  
2. Add a message: `Add PERT chart using Mermaid`.  
3. Choose **Commit directly to the main branch**.  
4. Click **Commit changes**.  

---

# **Step 6: View Your PERT Chart**
1. Go back to the README (main repo page).  
2. You should see the **diagram rendered** inline.  
3. If it doesn’t render, sometimes you need to:
   - Rename the file to `PERT.md` instead of `README.md`  
   - Open that file directly in GitHub to see the diagram.  

---

# **Step 7: Optional — Clone to Your Computer**
If you want to edit locally later:
1. Install [Git](https://git-scm.com/).  
2. Open Terminal/Command Prompt:  
```bash
git clone https://github.com/YOUR_USERNAME/car-rental-project.git
cd car-rental-project
