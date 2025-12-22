# 📘 Directus Event Management Assessment
## 📌 Project Overview

This project is an event management backend built using Directus and PostgreSQL, designed to manage events, categories, and user registrations with real-world business rules enforced through Directus Flows.

## The system supports:

- Event categorization (M2M)
- Capacity-limited registrations  
- Duplicate email prevention per event (bonus feature)
- Automatic calculation of remaining spots  
- Automated slug generation for categories  

All validation and automation logic is implemented using Directus Flows, following modern Directus 11 best practices.

## 🛠️ Tech Stack

- Directus (Headless CMS / Backend)  
- PostgreSQL (Database)  
- Docker & Docker Compose  
- VS Code (Development environment)  

## 🚀 Setup Instructions
### Prerequisites
- Ensure Docker Desktop is installed and running on your machine.
- Docker Compose enabled
### Installation Steps
1. Clone/Extract the submission ZIP file into a local folder named `Directus Assessment`  

  Clone the repository:
```terminal
git clone https://github.com/MohammadhRimaz/Directus-Assessment.git
cd Directus Assessment
```

2. Start Directus using Docker:
```terminal
docker compose up -d
```

4. Access Directus Admin Panel:
http://localhost:8055

5. Credentials: Use the ADMIN_EMAIL and ADMIN_PASSWORD defined in your `docker-compose.yml`.

> The Directus instance will connect automatically to the PostgreSQL database defined in docker-compose.yml.

## 🧩 ERD Diagram (Data Model Overview)

**Entities:**
1. Categories  
2. Events
3. Registrations
4. events_categories: A junction collection created to handle the Many-to-Many (M2M) relationship between events and categories.

**Relationships:**
1. Events ↔ Categories → Many-to-Many (M2M)
2. Registrations → Events → Many-to-One (M2O)

📸 Refer to the ERD screenshot included in the Screenshots folder. ![Alt text for the image](Screenshots/Data_Models_+_Relations.png)

## 🧠 Data Model Explanation
1. Categories
- Stores event classifications (Technology, Workshop, etc.)  
- Includes an auto-generated slug field
- Designed to be reusable across multiple events  

2. Events
- Contains event metadata (name, capacity, spots_remaining)  
- Linked to multiple categories using M2M  
- spots_remaining is system-managed and not manually edited

3. Registrations
- Represents user sign-ups for events    
- Linked to a single event
- Uses email as a primary identifier for validation rules

**Why this design?**
- Reflects real-world event systems  
- Avoids data duplication  
- Enables scalable validation logic using flows instead of database constraints  

## 🔐 Permissions Explanation
1. Admin Role
- Full access to all collections
- Can manage data, flows, and system settings

2. Manager Role   
- Full access to manage events and categories
- view registrations
- restricted from modifying system settings.

3. Public / User Role
- Can create registrations  
- Cannot modify events or categories
- Cannot bypass validation rules  

**Reasoning:**
- Ensures data integrity  
- Prevents unauthorized edits  
- Keeps business rules enforced centrally via flows  

## 🔄 Flows Explanation
### 1️⃣ Capacity Enforcement (Blocking Flow)

**Trigger:**   
- registrations.create (Filter / Blocking)

**Logic:**
- Reads event capacity
- Counts existing registrations for the event
- If registrations ≥ capacity → throws an error

**Result:**
- Prevents overbooking
- Ensures transactional safety

### 2️⃣ Duplicate Email Prevention (Bonus Feature)

**Trigger:** 
- registrations.create (Filter / Blocking)

**Logic:**
- Checks for an existing registration with the same email and event
- If found → throws an error

**Result:**
- Prevents duplicate registrations per event  
- Allows same email for different events  

### 3️⃣ Auto-Calculate spots_remaining (Derived Data)

**Implementation Approach:**
- Two separate flows were used for accuracy and stability.

#### Flow A:
---
**Triggers:** 
- registrations.update, events.create
- Reads event capacity
- Counts registrations
- Updates spots_remaining

#### Flow B:
---
**Trigger:**   
- registrations.delete  
- Recalculates and updates spots_remaining
- Both flows end with an Update Data operation on the Events collection.  

**Why this approach?**

- Ensures spots_remaining stays accurate across all lifecycle changes
- Prevents stale or inconsistent data  
- Avoids race conditions  

### 4️⃣ Slug Auto-Generation

**Trigger:**   
- categories.create & categories.update (Action / Non-blocking)

**Logic:**
- Generates a URL-safe slug from the name  
- Applied automatically, including during imports  

**Result:**
- Clean, consistent slugs  
- No manual intervention required  

## 📥 Data Import

- Categories imported via CSV (name only)  
- Slugs generated automatically using Flows
- Events created manually to respect flow logic
- Categories assigned using M2M relationship  

📸 Screenshots included showing imported data and relationships. ![Categories Data Collection](Screenshots/Categories_Data_Collection.png)

## 🧪 Validation & Testing

The following scenarios were tested successfully:

- Valid registration → succeeds
- Duplicate email for same event → blocked
- Registration when event is full → blocked
- spots_remaining updates correctly on create and delete  
- All validation errors return meaningful messages.

## ⚠️ Challenges Faced & Solutions
**1️⃣ Slug Generation Issues**
- Slugs were not generated during CSV import
- Learned that UI slugify does not apply to imports
- Solved by enabling and triggering Flow on updates

**2️⃣ spots_remaining Flow Issues**
- Initial single-flow approach caused transactional conflicts  
- Solved by separating logic into two lifecycle-specific flows  

**3️⃣ Directus UI & Documentation Changes**
- UI differed from older tutorials
- Carefully reviewed latest Directus documentation  
- Adapted logic accordingly and validated through testing  
- Used AI assistance to reason through edge cases

## 📸 Screenshots

All required screenshots are included in the Screenshots folder:
- Categories with auto-generated slugs  
- Events with assigned categories  
- Duplicate email error
- Event full error
- spots_remaining updates  

## ✅ Conclusion

This project demonstrates:
- Strong understanding of Directus architecture
- Proper use of Flows for business logic
- Clean schema design  
- Defensive validation strategies  
- Real-world backend reasoning

