# Database Development Guide - Divyansh
## Smart Healthcare Assistant Database

---

## Your Responsibilities

As the database engineer, you will:
1. Design and implement the MySQL database schema
2. Create table structures with proper relationships
3. Set up indexes for query optimization
4. Write seed data scripts for initial medicines and symptoms
5. Implement data migration strategies
6. Create backup and restore procedures
7. Optimize database performance
8. Ensure data integrity and consistency

---

## Database Project Structure

```
database/
├── schema/
│   ├── 01_create_database.sql      # Database creation
│   ├── 02_create_tables.sql        # Table definitions
│   ├── 03_create_indexes.sql       # Performance indexes
│   ├── 04_create_constraints.sql   # Foreign keys, checks
│   └── 05_create_views.sql         # Useful views
│
├── migrations/
│   ├── alembic/                    # Alembic migration files
│   └── manual/                     # Manual migration scripts
│
├── seed_data/
│   ├── 01_seed_symptoms.sql        # Initial symptoms
│   ├── 02_seed_medicines.sql       # Initial medicines
│   ├── 03_seed_mappings.sql        # Symptom-medicine mappings
│   └── 04_seed_combinations.sql    # Known combinations
│
├── scripts/
│   ├── init_database.sh            # Complete setup script
│   ├── backup_database.sh          # Backup script
│   ├── restore_database.sh         # Restore script
│   ├── reset_database.sh           # Reset for development
│   └── performance_check.sql       # Query performance check
│
├── data/
│   ├── symptoms.csv                # Symptom data export
│   ├── medicines.csv               # Medicine data export
│   └── mappings.csv                # Mapping data export
│
├── docs/
│   ├── ERD.png                     # Entity Relationship Diagram
│   ├── DATA_DICTIONARY.md          # Complete data dictionary
│   └── QUERY_EXAMPLES.md           # Common queries
│
└── README.md
```

---

## Database Schema Design

### Entity Relationship Diagram (ERD)

```
┌─────────────────┐
│    SYMPTOMS     │
│─────────────────│
│ id (PK)         │
│ name            │
│ description     │
│ parent_id (FK)  │──┐
│ level           │  │
│ is_terminal     │  │ Self-referencing
│ display_order   │  │ (Parent-Child)
│ created_at      │  │
│ updated_at      │◄─┘
└────────┬────────┘
         │
         │ Many-to-Many
         │
         ▼
┌──────────────────────────┐
│ SYMPTOM_MEDICINE_MAPPING │
│──────────────────────────│
│ id (PK)                  │
│ symptom_id (FK)          │
│ medicine_id (FK)         │
│ confidence_score         │
│ priority                 │
│ notes                    │
│ created_at               │
│ updated_at               │
└────────┬─────────────────┘
         │
         │ Many-to-One
         │
         ▼
┌─────────────────┐
│    MEDICINES    │
│─────────────────│
│ id (PK)         │
│ name            │
│ generic_name    │
│ category        │
│ description     │
│ dosage_info     │
│ usage_instr     │
│ warnings        │
│ is_active       │
│ is_otc          │
│ created_at      │
│ updated_at      │
└─────────────────┘

┌──────────────────────┐
│ SYMPTOM_COMBINATIONS │
│──────────────────────│
│ id (PK)              │
│ symptom_ids (JSON)   │
│ condition_name       │
│ description          │
│ confidence_boost     │
│ created_at           │
│ updated_at           │
└──────────────────────┘
```

---

## Complete SQL Schema

### 01_create_database.sql

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS healthcare_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE healthcare_db;

-- Create user (optional, for production)
-- CREATE USER IF NOT EXISTS 'healthcare_user'@'localhost' IDENTIFIED BY 'secure_password';
-- GRANT ALL PRIVILEGES ON healthcare_db.* TO 'healthcare_user'@'localhost';
-- FLUSH PRIVILEGES;
```

### 02_create_tables.sql

```sql
USE healthcare_db;


CREATE TABLE IF NOT EXISTS symptoms (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    parent_id INT DEFAULT NULL,
    level INT NOT NULL DEFAULT 1 COMMENT '1=root, 2=severity, 3=additional',
    is_terminal BOOLEAN NOT NULL DEFAULT FALSE COMMENT 'Can this be a final selection?',
    display_order INT NOT NULL DEFAULT 0 COMMENT 'Order for UI display',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Self-referencing foreign key
    CONSTRAINT fk_symptom_parent
        FOREIGN KEY (parent_id)
        REFERENCES symptoms(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    
    -- Ensure valid level values
    CONSTRAINT chk_symptom_level
        CHECK (level BETWEEN 1 AND 3),
    
    -- Ensure display order is non-negative
    CONSTRAINT chk_display_order
        CHECK (display_order >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
COMMENT='Hierarchical symptom data with parent-child relationships';


CREATE TABLE IF NOT EXISTS medicines (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    generic_name VARCHAR(200),
    category VARCHAR(100) NOT NULL,
    description TEXT,
    dosage_info TEXT,
    usage_instructions TEXT,
    warnings TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_otc BOOLEAN NOT NULL DEFAULT TRUE COMMENT 'Over-the-counter availability',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
COMMENT='Medicine information and details';


CREATE TABLE IF NOT EXISTS symptom_medicine_mappings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    symptom_id INT NOT NULL,
    medicine_id INT NOT NULL,
    confidence_score DECIMAL(5,2) NOT NULL DEFAULT 75.00 COMMENT 'Confidence level (0-100)',
    priority INT NOT NULL DEFAULT 1 COMMENT 'Lower number = higher priority',
    notes TEXT COMMENT 'Why this medicine is suggested for this symptom',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign keys
    CONSTRAINT fk_mapping_symptom
        FOREIGN KEY (symptom_id)
        REFERENCES symptoms(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    
    CONSTRAINT fk_mapping_medicine
        FOREIGN KEY (medicine_id)
        REFERENCES medicines(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    
    -- Ensure confidence score is valid
    CONSTRAINT chk_confidence_score
        CHECK (confidence_score BETWEEN 0 AND 100),
    
    -- Ensure priority is positive
    CONSTRAINT chk_priority
        CHECK (priority > 0),
    
    -- Prevent duplicate mappings
    UNIQUE KEY uk_symptom_medicine (symptom_id, medicine_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
COMMENT='Many-to-many relationship between symptoms and medicines';

CREATE TABLE IF NOT EXISTS symptom_combinations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    symptom_ids TEXT NOT NULL COMMENT 'JSON array of symptom IDs, e.g., "[1,5,8]"',
    condition_name VARCHAR(200) NOT NULL,
    description TEXT,
    confidence_boost DECIMAL(5,2) NOT NULL DEFAULT 10.00 COMMENT 'Additional confidence for this combo',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Ensure boost is reasonable
    CONSTRAINT chk_confidence_boost
        CHECK (confidence_boost BETWEEN 0 AND 50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
COMMENT='Known symptom combinations and their associated conditions';

CREATE TABLE IF NOT EXISTS audit_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    record_id INT NOT NULL,
    action VARCHAR(10) NOT NULL COMMENT 'INSERT, UPDATE, DELETE',
    old_values JSON,
    new_values JSON,
    user_id VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
COMMENT='Audit trail for important data changes';
```

### 03_create_indexes.sql

```sql
USE healthcare_db;

-- Index on name for searching
CREATE INDEX idx_symptom_name ON symptoms(name);

-- Index on parent_id for tree traversal
CREATE INDEX idx_symptom_parent ON symptoms(parent_id);

-- Index on level for filtering by hierarchy level
CREATE INDEX idx_symptom_level ON symptoms(level);

-- Composite index for common queries
CREATE INDEX idx_symptom_parent_order ON symptoms(parent_id, display_order);

-- Index on name for searching
CREATE INDEX idx_medicine_name ON medicines(name);

-- Index on generic name
CREATE INDEX idx_medicine_generic ON medicines(generic_name);

-- Index on category for filtering
CREATE INDEX idx_medicine_category ON medicines(category);

-- Index on is_active for filtering active medicines
CREATE INDEX idx_medicine_active ON medicines(is_active);

-- Full-text search index for medicine search
CREATE FULLTEXT INDEX idx_medicine_search ON medicines(name, generic_name, description);

-- Index on symptom_id for lookups
CREATE INDEX idx_mapping_symptom ON symptom_medicine_mappings(symptom_id);

-- Index on medicine_id for reverse lookups
CREATE INDEX idx_mapping_medicine ON symptom_medicine_mappings(medicine_id);

-- Composite index for sorting by confidence and priority
CREATE INDEX idx_mapping_score_priority 
ON symptom_medicine_mappings(symptom_id, confidence_score DESC, priority ASC);

-- Index on symptom_ids for combination lookup
CREATE INDEX idx_combination_symptoms ON symptom_combinations(symptom_ids(255));

-- Index on condition name
CREATE INDEX idx_combination_condition ON symptom_combinations(condition_name);
```

### 04_create_constraints.sql

```sql
USE healthcare_db;

-- Additional constraints beyond table creation

-- Ensure symptom name is unique within same parent
-- (Different parents can have same child names)
ALTER TABLE symptoms
ADD CONSTRAINT uk_symptom_name_parent 
UNIQUE (name, parent_id);

-- Ensure medicine name is unique
ALTER TABLE medicines
ADD CONSTRAINT uk_medicine_name 
UNIQUE (name);

-- Add triggers for data validation and audit

DELIMITER //

CREATE TRIGGER trg_prevent_symptom_circle
BEFORE UPDATE ON symptoms
FOR EACH ROW
BEGIN
    DECLARE v_parent INT;
    DECLARE v_count INT DEFAULT 0;
    
    SET v_parent = NEW.parent_id;
    
    -- Traverse up the tree to check for circles
    WHILE v_parent IS NOT NULL AND v_count < 10 DO
        IF v_parent = NEW.id THEN
            SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Circular reference detected in symptom hierarchy';
        END IF;
        
        SELECT parent_id INTO v_parent
        FROM symptoms
        WHERE id = v_parent;
        
        SET v_count = v_count + 1;
    END WHILE;
END//

DELIMITER ;

DELIMITER //

CREATE TRIGGER trg_symptom_level
BEFORE INSERT ON symptoms
FOR EACH ROW
BEGIN
    DECLARE parent_level INT;
    
    IF NEW.parent_id IS NOT NULL THEN
        SELECT level INTO parent_level
        FROM symptoms
        WHERE id = NEW.parent_id;
        
        SET NEW.level = parent_level + 1;
    ELSE
        SET NEW.level = 1;
    END IF;
END//

DELIMITER ;
```

### 05_create_views.sql

```sql
USE healthcare_db;

CREATE OR REPLACE VIEW v_symptom_tree AS
SELECT 
    s.id,
    s.name,
    s.description,
    s.parent_id,
    s.level,
    s.is_terminal,
    s.display_order,
    p.name AS parent_name,
    COUNT(DISTINCT c.id) AS child_count,
    COUNT(DISTINCT m.medicine_id) AS medicine_count
FROM symptoms s
LEFT JOIN symptoms p ON s.parent_id = p.id
LEFT JOIN symptoms c ON c.parent_id = s.id
LEFT JOIN symptom_medicine_mappings m ON s.id = m.symptom_id
GROUP BY s.id, s.name, s.description, s.parent_id, s.level, 
         s.is_terminal, s.display_order, p.name;

CREATE OR REPLACE VIEW v_medicine_suggestions AS
SELECT 
    m.id AS medicine_id,
    m.name AS medicine_name,
    m.generic_name,
    m.category,
    m.description,
    m.dosage_info,
    m.usage_instructions,
    m.warnings,
    m.is_otc,
    s.id AS symptom_id,
    s.name AS symptom_name,
    sm.confidence_score,
    sm.priority,
    sm.notes
FROM medicines m
JOIN symptom_medicine_mappings sm ON m.id = sm.medicine_id
JOIN symptoms s ON sm.symptom_id = s.id
WHERE m.is_active = TRUE
ORDER BY sm.confidence_score DESC, sm.priority ASC;

CREATE OR REPLACE VIEW v_medicine_stats AS
SELECT 
    category,
    COUNT(*) AS total_medicines,
    SUM(CASE WHEN is_active = TRUE THEN 1 ELSE 0 END) AS active_medicines,
    SUM(CASE WHEN is_otc = TRUE THEN 1 ELSE 0 END) AS otc_medicines,
    AVG(CHAR_LENGTH(dosage_info)) AS avg_dosage_length
FROM medicines
GROUP BY category
ORDER BY total_medicines DESC;

CREATE OR REPLACE VIEW v_symptom_coverage AS
SELECT 
    s.id,
    s.name,
    s.level,
    COUNT(DISTINCT sm.medicine_id) AS medicines_mapped,
    ROUND(AVG(sm.confidence_score), 2) AS avg_confidence
FROM symptoms s
LEFT JOIN symptom_medicine_mappings sm ON s.id = sm.symptom_id
GROUP BY s.id, s.name, s.level
ORDER BY medicines_mapped DESC;
```

---

## Seed Data Scripts

### 01_seed_symptoms.sql

```sql
USE healthcare_db;

-- Clean existing data (for fresh setup)
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE symptom_medicine_mappings;
TRUNCATE TABLE symptom_combinations;
TRUNCATE TABLE symptoms;
SET FOREIGN_KEY_CHECKS = 1;

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Fever', 'Elevated body temperature above normal range', NULL, 1, FALSE, 1),
('Headache', 'Pain or discomfort in the head or face area', NULL, 1, FALSE, 2),
('Cough', 'Sudden expulsion of air from lungs', NULL, 1, FALSE, 3),
('Cold', 'Common viral infection of upper respiratory tract', NULL, 1, FALSE, 4),
('Body Pain', 'General muscle or joint discomfort', NULL, 1, FALSE, 5),
('Stomach Pain', 'Abdominal discomfort or pain', NULL, 1, FALSE, 6),
('Nausea', 'Feeling of sickness with urge to vomit', NULL, 1, FALSE, 7),
('Diarrhea', 'Frequent loose or liquid bowel movements', NULL, 1, FALSE, 8),
('Constipation', 'Difficulty in bowel movements', NULL, 1, FALSE, 9),
('Skin Rash', 'Change in skin color or texture', NULL, 1, FALSE, 10),
('Allergies', 'Immune system reaction to foreign substance', NULL, 1, FALSE, 11),
('Sore Throat', 'Pain or irritation in throat', NULL, 1, FALSE, 12);

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Mild Fever', 'Body temperature 99-100.4°F (37.2-38°C)', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Fever' LIMIT 1) AS tmp), 2, TRUE, 1),
('Moderate Fever', 'Body temperature 100.4-102.2°F (38-39°C)', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Fever' LIMIT 1) AS tmp), 2, TRUE, 2),
('High Fever', 'Body temperature above 102.2°F (39°C)', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Fever' LIMIT 1) AS tmp), 2, TRUE, 3);

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Tension Headache', 'Dull, aching head pain with tightness', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Headache' LIMIT 1) AS tmp), 2, TRUE, 1),
('Migraine', 'Severe throbbing pain, often one-sided', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Headache' LIMIT 1) AS tmp), 2, TRUE, 2),
('Sinus Headache', 'Pain in forehead, cheeks, or bridge of nose', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Headache' LIMIT 1) AS tmp), 2, TRUE, 3);

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Dry Cough', 'Non-productive cough without mucus', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cough' LIMIT 1) AS tmp), 2, TRUE, 1),
('Wet Cough', 'Productive cough with mucus or phlegm', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cough' LIMIT 1) AS tmp), 2, TRUE, 2),
('Persistent Cough', 'Cough lasting more than 2 weeks', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cough' LIMIT 1) AS tmp), 2, TRUE, 3);

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Upper Stomach Pain', 'Pain in upper abdomen region', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Stomach Pain' LIMIT 1) AS tmp), 2, TRUE, 1),
('Lower Stomach Pain', 'Pain in lower abdomen region', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Stomach Pain' LIMIT 1) AS tmp), 2, TRUE, 2),
('Cramps', 'Sudden sharp abdominal pain', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Stomach Pain' LIMIT 1) AS tmp), 2, TRUE, 3);

INSERT INTO symptoms (name, description, parent_id, level, is_terminal, display_order) VALUES
('Runny Nose', 'Excess nasal drainage', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cold' LIMIT 1) AS tmp), 2, TRUE, 1),
('Stuffy Nose', 'Nasal congestion', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cold' LIMIT 1) AS tmp), 2, TRUE, 2),
('Sneezing', 'Forceful expulsion of air from nose', 
    (SELECT id FROM (SELECT id FROM symptoms WHERE name = 'Cold' LIMIT 1) AS tmp), 2, TRUE, 3);

-- Verify data
SELECT 'Symptoms inserted successfully!' AS status;
SELECT level, COUNT(*) AS count FROM symptoms GROUP BY level ORDER BY level;
```

### 02_seed_medicines.sql

```sql
USE healthcare_db;

-- Clean existing data
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE medicines;
SET FOREIGN_KEY_CHECKS = 1;

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Paracetamol 500mg', 'Acetaminophen', 'Antipyretic/Analgesic', 
'Commonly used for mild to moderate pain and fever reduction',
'Adults: 500-1000mg every 4-6 hours (max 4000mg/day). Children: As per weight-based dosing.',
'Take with or without food. Do not exceed maximum daily dose.',
'Do not use with other acetaminophen-containing products. Consult doctor if you have liver disease.',
TRUE, TRUE),

('Paracetamol 650mg', 'Acetaminophen', 'Antipyretic/Analgesic',
'Higher strength for moderate fever and pain',
'Adults: 650mg every 4-6 hours as needed (max 4000mg/day)',
'Can be taken with or without food. Stay hydrated.',
'Avoid alcohol while taking this medication. Do not exceed recommended dose.',
TRUE, TRUE),

('Ibuprofen 400mg', 'Ibuprofen', 'NSAID',
'Anti-inflammatory pain reliever and fever reducer',
'Adults: 400mg every 4-6 hours (max 1200mg/day for OTC). Take with food.',
'Take with food or milk to reduce stomach upset.',
'May cause stomach irritation. Not suitable if you have stomach ulcers. Consult doctor if you have kidney disease.',
TRUE, TRUE),

('Aspirin 325mg', 'Acetylsalicylic Acid', 'NSAID',
'Pain relief, fever reduction, and anti-inflammatory',
'Adults: 325-650mg every 4 hours as needed',
'Take with full glass of water. Preferably with food.',
'NOT for children under 16. May cause Reye syndrome in children. Avoid if you have bleeding disorders.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Diclofenac Sodium 50mg', 'Diclofenac', 'NSAID',
'Strong anti-inflammatory for moderate to severe pain',
'Adults: 50mg 2-3 times daily',
'Take with food. Do not crush or chew enteric-coated tablets.',
'May increase risk of heart attack or stroke. Not for long-term use without doctor supervision.',
TRUE, FALSE),

('Naproxen 250mg', 'Naproxen', 'NSAID',
'Long-acting pain relief and anti-inflammatory',
'Adults: 250-500mg twice daily',
'Take with food or milk.',
'May cause stomach bleeding. Consult doctor if you have heart disease.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Dextromethorphan Syrup', 'Dextromethorphan', 'Antitussive',
'Suppresses dry cough',
'Adults: 10-20mg every 4 hours (max 120mg/day)',
'Measure with provided cup or spoon.',
'May cause drowsiness. Do not drive after taking. Not for children under 6.',
TRUE, TRUE),

('Guaifenesin Syrup', 'Guaifenesin', 'Expectorant',
'Helps loosen mucus in chest and throat',
'Adults: 200-400mg every 4 hours',
'Drink plenty of water to help loosen mucus.',
'Consult doctor if cough persists more than 7 days.',
TRUE, TRUE),

('Cetirizine 10mg', 'Cetirizine', 'Antihistamine',
'Relieves allergy symptoms and runny nose',
'Adults: 10mg once daily',
'Can be taken with or without food.',
'May cause mild drowsiness in some people.',
TRUE, TRUE),

('Loratadine 10mg', 'Loratadine', 'Antihistamine',
'Non-drowsy allergy relief',
'Adults: 10mg once daily',
'Take with or without food.',
'Non-sedating. Safe for daytime use.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Omeprazole 20mg', 'Omeprazole', 'Proton Pump Inhibitor',
'Reduces stomach acid for heartburn and acid reflux',
'Adults: 20mg once daily before breakfast',
'Swallow whole. Do not crush or chew.',
'May take several days to show full effect. Not for immediate relief.',
TRUE, TRUE),

('Ranitidine 150mg', 'Ranitidine', 'H2 Blocker',
'Reduces stomach acid production',
'Adults: 150mg twice daily or 300mg at bedtime',
'Can be taken with or without food.',
'Consult doctor if symptoms persist after 2 weeks.',
TRUE, TRUE),

('Antacid Tablets', 'Calcium Carbonate', 'Antacid',
'Quick relief from heartburn and acid indigestion',
'Adults: 2-4 tablets as needed (max 16 tablets/day)',
'Chew thoroughly before swallowing.',
'Do not use for more than 2 weeks without consulting doctor.',
TRUE, TRUE),

('Loperamide 2mg', 'Loperamide', 'Antidiarrheal',
'Slows down intestinal movement for diarrhea relief',
'Adults: 4mg initially, then 2mg after each loose stool (max 16mg/day)',
'Take with water. Stop if no improvement after 48 hours.',
'Do not use if you have bloody diarrhea or high fever. Seek medical attention.',
TRUE, TRUE),

('Oral Rehydration Salts (ORS)', 'Electrolyte Solution', 'Rehydration',
'Replaces fluids and electrolytes lost during diarrhea',
'Mix 1 packet with 1 liter of clean water. Drink as needed.',
'Prepare fresh solution. Discard after 24 hours.',
'Essential for preventing dehydration. Safe for all ages.',
TRUE, TRUE),

('Bisacodyl 5mg', 'Bisacodyl', 'Laxative',
'Stimulant laxative for constipation relief',
'Adults: 5-10mg at bedtime',
'Swallow whole with water. Do not take with milk or antacids.',
'Do not use for more than 1 week. May cause cramping.',
TRUE, TRUE),

('Lactulose Solution', 'Lactulose', 'Osmotic Laxative',
'Gentle laxative for chronic constipation',
'Adults: 15-30ml daily',
'Can mix with water or juice.',
'May take 24-48 hours to work. Increase fluid intake.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Hydrocortisone Cream 1%', 'Hydrocortisone', 'Topical Corticosteroid',
'Reduces inflammation and itching from rashes',
'Apply thin layer to affected area 2-3 times daily',
'Clean and dry area before application.',
'Not for face or large areas without doctor advice. Do not use for more than 1 week.',
TRUE, TRUE),

('Calamine Lotion', 'Calamine', 'Topical Antipruritic',
'Soothes skin irritation and itching',
'Apply to affected area 3-4 times daily as needed',
'Shake well before use. Do not apply to broken skin.',
'For external use only.',
TRUE, TRUE),

('Diclofenac Gel', 'Diclofenac', 'Topical NSAID',
'Relieves muscle and joint pain',
'Apply to painful area 3-4 times daily',
'Massage gently into skin. Wash hands after application.',
'Avoid contact with eyes and mucous membranes.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Chlorhexidine Mouthwash', 'Chlorhexidine Gluconate', 'Antiseptic Mouthwash',
'Treats sore throat and mouth infections',
'Rinse with 10ml for 30 seconds, 2-3 times daily',
'Do not swallow. Do not rinse mouth with water after use.',
'May cause temporary staining of teeth.',
TRUE, TRUE),

('Throat Lozenges', 'Benzocaine/Menthol', 'Oral Anesthetic',
'Provides temporary relief from sore throat',
'Dissolve 1 lozenge slowly in mouth every 2-3 hours',
'Do not chew or swallow whole.',
'Not for children under 6 years.',
TRUE, TRUE);

INSERT INTO medicines (name, generic_name, category, description, dosage_info, usage_instructions, warnings, is_active, is_otc) VALUES

('Vitamin C 500mg', 'Ascorbic Acid', 'Vitamin Supplement',
'Supports immune system and helps fight infections',
'Adults: 500mg daily',
'Take with food for better absorption.',
'Excessive intake may cause stomach upset.',
TRUE, TRUE),

('Zinc Sulfate 20mg', 'Zinc', 'Mineral Supplement',
'Supports immune function and wound healing',
'Adults: 20mg daily with food',
'Take with meals to reduce stomach upset.',
'Do not exceed recommended dose. May cause nausea if taken on empty stomach.',
TRUE, TRUE),

('Multivitamin Tablets', 'Mixed Vitamins', 'Multivitamin',
'Daily nutritional supplement',
'Adults: 1 tablet daily',
'Take with food.',
'Not a substitute for balanced diet.',
TRUE, TRUE);

-- Verify data
SELECT 'Medicines inserted successfully!' AS status;
SELECT category, COUNT(*) AS count FROM medicines GROUP BY category ORDER BY category;
SELECT 
    COUNT(*) AS total_medicines,
    SUM(CASE WHEN is_otc = TRUE THEN 1 ELSE 0 END) AS otc_medicines
FROM medicines;
```

### 03_seed_mappings.sql

```sql
USE healthcare_db;

-- Clean existing data
TRUNCATE TABLE symptom_medicine_mappings;

-- This script creates the relationships between symptoms and medicines (Sab examples hain destroyer to samajh ke karna theek)
-- Format: (symptom_id, medicine_id, confidence_score, priority, notes)

-- Mild Fever
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Mild Fever'), 
 (SELECT id FROM medicines WHERE name = 'Paracetamol 500mg'), 
 90, 1, 'First-line treatment for mild fever'),
 
((SELECT id FROM symptoms WHERE name = 'Mild Fever'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 85, 2, 'Alternative if paracetamol is not suitable');

-- Moderate Fever
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Moderate Fever'), 
 (SELECT id FROM medicines WHERE name = 'Paracetamol 650mg'), 
 92, 1, 'Higher strength for moderate fever'),
 
((SELECT id FROM symptoms WHERE name = 'Moderate Fever'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 88, 2, 'Strong anti-inflammatory effect');

-- High Fever
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'High Fever'), 
 (SELECT id FROM medicines WHERE name = 'Paracetamol 650mg'), 
 85, 1, 'Helps reduce high fever'),
 
((SELECT id FROM symptoms WHERE name = 'High Fever'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 88, 1, 'Effective for high fever with inflammation');

-- Tension Headache
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Tension Headache'), 
 (SELECT id FROM medicines WHERE name = 'Paracetamol 500mg'), 
 90, 1, 'Effective for tension headaches'),
 
((SELECT id FROM symptoms WHERE name = 'Tension Headache'), 
 (SELECT id FROM medicines WHERE name = 'Aspirin 325mg'), 
 85, 2, 'Alternative pain relief');

-- Migraine
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Migraine'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 88, 1, 'Strong anti-inflammatory for migraines'),
 
((SELECT id FROM symptoms WHERE name = 'Migraine'), 
 (SELECT id FROM medicines WHERE name = 'Naproxen 250mg'), 
 85, 2, 'Long-acting relief');

-- Sinus Headache
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Sinus Headache'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 87, 1, 'Reduces sinus inflammation'),
 
((SELECT id FROM symptoms WHERE name = 'Sinus Headache'), 
 (SELECT id FROM medicines WHERE name = 'Cetirizine 10mg'), 
 80, 2, 'Helps with congestion');

-- Dry Cough
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Dry Cough'), 
 (SELECT id FROM medicines WHERE name = 'Dextromethorphan Syrup'), 
 92, 1, 'Suppresses dry cough effectively');

-- Wet Cough
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Wet Cough'), 
 (SELECT id FROM medicines WHERE name = 'Guaifenesin Syrup'), 
 90, 1, 'Helps loosen and expel mucus');

-- Runny Nose
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Runny Nose'), 
 (SELECT id FROM medicines WHERE name = 'Cetirizine 10mg'), 
 88, 1, 'Stops runny nose from allergies'),
 
((SELECT id FROM symptoms WHERE name = 'Runny Nose'), 
 (SELECT id FROM medicines WHERE name = 'Loratadine 10mg'), 
 85, 2, 'Non-drowsy alternative');

-- Stuffy Nose
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Stuffy Nose'), 
 (SELECT id FROM medicines WHERE name = 'Cetirizine 10mg'), 
 82, 1, 'Reduces nasal congestion');

-- Upper Stomach Pain (Acid-related)
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Upper Stomach Pain'), 
 (SELECT id FROM medicines WHERE name = 'Omeprazole 20mg'), 
 90, 1, 'Reduces stomach acid'),
 
((SELECT id FROM symptoms WHERE name = 'Upper Stomach Pain'), 
 (SELECT id FROM medicines WHERE name = 'Antacid Tablets'), 
 85, 2, 'Quick relief from acidity');

-- Nausea
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Nausea'), 
 (SELECT id FROM medicines WHERE name = 'Omeprazole 20mg'), 
 75, 1, 'May help if nausea is acid-related');

-- Diarrhea
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Diarrhea'), 
 (SELECT id FROM medicines WHERE name = 'Loperamide 2mg'), 
 90, 1, 'Stops diarrhea quickly'),
 
((SELECT id FROM symptoms WHERE name = 'Diarrhea'), 
 (SELECT id FROM medicines WHERE name = 'Oral Rehydration Salts (ORS)'), 
 95, 1, 'Prevents dehydration - ESSENTIAL');

-- Constipation
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Constipation'), 
 (SELECT id FROM medicines WHERE name = 'Bisacodyl 5mg'), 
 88, 1, 'Fast-acting relief'),
 
((SELECT id FROM symptoms WHERE name = 'Constipation'), 
 (SELECT id FROM medicines WHERE name = 'Lactulose Solution'), 
 85, 2, 'Gentle, long-term option');

-- Skin Rash
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Skin Rash'), 
 (SELECT id FROM medicines WHERE name = 'Hydrocortisone Cream 1%'), 
 90, 1, 'Reduces inflammation and itching'),
 
((SELECT id FROM symptoms WHERE name = 'Skin Rash'), 
 (SELECT id FROM medicines WHERE name = 'Calamine Lotion'), 
 82, 2, 'Soothes irritated skin');

-- Allergies (General)
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Allergies'), 
 (SELECT id FROM medicines WHERE name = 'Cetirizine 10mg'), 
 92, 1, 'Broad-spectrum allergy relief'),
 
((SELECT id FROM symptoms WHERE name = 'Allergies'), 
 (SELECT id FROM medicines WHERE name = 'Loratadine 10mg'), 
 90, 2, 'Non-drowsy option');

-- Sore Throat
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Sore Throat'), 
 (SELECT id FROM medicines WHERE name = 'Chlorhexidine Mouthwash'), 
 88, 1, 'Antiseptic throat rinse'),
 
((SELECT id FROM symptoms WHERE name = 'Sore Throat'), 
 (SELECT id FROM medicines WHERE name = 'Throat Lozenges'), 
 85, 2, 'Soothing relief'),
 
((SELECT id FROM symptoms WHERE name = 'Sore Throat'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 80, 3, 'Reduces inflammation and pain');

-- Body Pain (General)
INSERT INTO symptom_medicine_mappings (symptom_id, medicine_id, confidence_score, priority, notes) VALUES
((SELECT id FROM symptoms WHERE name = 'Body Pain'), 
 (SELECT id FROM medicines WHERE name = 'Ibuprofen 400mg'), 
 90, 1, 'Effective for general body aches'),
 
((SELECT id FROM symptoms WHERE name = 'Body Pain'), 
 (SELECT id FROM medicines WHERE name = 'Paracetamol 500mg'), 
 85, 2, 'Mild pain relief'),
 
((SELECT id FROM symptoms WHERE name = 'Body Pain'), 
 (SELECT id FROM medicines WHERE name = 'Diclofenac Gel'), 
 82, 3, 'Topical relief for localized pain');

-- Verify data
SELECT 'Mappings inserted successfully!' AS status;
SELECT 
    s.name AS symptom,
    COUNT(DISTINCT m.medicine_id) AS medicines_mapped
FROM symptoms s
LEFT JOIN symptom_medicine_mappings m ON s.id = m.symptom_id
WHERE s.is_terminal = TRUE
GROUP BY s.name
ORDER BY medicines_mapped DESC;
```

### 04_seed_combinations.sql

```sql
USE healthcare_db;

-- Clean existing data
TRUNCATE TABLE symptom_combinations;

-- This script defines known symptom combinations and their conditions
-- These help improve suggestion confidence when specific combinations are detected

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Runny Nose'),
    (SELECT id FROM symptoms WHERE name = 'Sneezing'),
    (SELECT id FROM symptoms WHERE name = 'Sore Throat')
),
'Common Cold',
'Viral upper respiratory infection with classic cold symptoms',
15.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'High Fever'),
    (SELECT id FROM symptoms WHERE name = 'Body Pain'),
    (SELECT id FROM symptoms WHERE name = 'Headache')
),
'Flu-like Symptoms',
'Combination of fever, body aches, and headache suggesting viral infection',
20.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Diarrhea'),
    (SELECT id FROM symptoms WHERE name = 'Nausea'),
    (SELECT id FROM symptoms WHERE name = 'Stomach Pain')
),
'Gastroenteritis',
'Inflammation of stomach and intestines, commonly called stomach flu',
18.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Upper Stomach Pain'),
    (SELECT id FROM symptoms WHERE name = 'Nausea')
),
'Acid Reflux / GERD',
'Gastroesophageal reflux causing stomach acid to flow back into esophagus',
12.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Sinus Headache'),
    (SELECT id FROM symptoms WHERE name = 'Stuffy Nose')
),
'Sinus Congestion',
'Inflammation of sinus cavities causing pressure and congestion',
10.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Runny Nose'),
    (SELECT id FROM symptoms WHERE name = 'Sneezing'),
    (SELECT id FROM symptoms WHERE name = 'Allergies')
),
'Allergic Rhinitis',
'Hay fever or allergic reaction affecting nose and airways',
15.0);

INSERT INTO symptom_combinations (symptom_ids, condition_name, description, confidence_boost) VALUES
(JSON_ARRAY(
    (SELECT id FROM symptoms WHERE name = 'Tension Headache'),
    (SELECT id FROM symptoms WHERE name = 'Mild Fever')
),
'Tension Headache with Fever',
'Stress or infection-related headache accompanied by low-grade fever',
8.0);

-- Verify data
SELECT 'Combinations inserted successfully!' AS status;
SELECT 
    id,
    condition_name,
    confidence_boost
FROM symptom_combinations
ORDER BY confidence_boost DESC;
```

---

## Database Management Scripts

### init_database.sh - Complete Setup

```bash
#!/bin/bash

# Smart Healthcare Assistant - Database Initialization Script
# Author: Divyansh
# Description: Complete database setup from scratch

set -e  # Exit on error

echo "========================================"
echo "Smart Healthcare Assistant DB Setup"
echo "========================================"
echo ""

# Configuration
DB_HOST="localhost"
DB_USER="root"
DB_PASSWORD=""
DB_NAME="healthcare_db"
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Prompt for password if not set
if [ -z "$DB_PASSWORD" ]; then
    read -sp "Enter MySQL root password: " DB_PASSWORD
    echo ""
fi

# Function to execute SQL file
execute_sql() {
    local file=$1
    local description=$2
    
    echo "Executing: $description..."
    mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASSWORD" < "$file"
    
    if [ $? -eq 0 ]; then
        echo "✓ $description completed successfully"
    else
        echo "✗ Error in $description"
        exit 1
    fi
    echo ""
}

# Main execution
echo "Step 1: Creating database..."
execute_sql "$SCRIPT_DIR/../schema/01_create_database.sql" "Database Creation"

echo "Step 2: Creating tables..."
execute_sql "$SCRIPT_DIR/../schema/02_create_tables.sql" "Table Creation"

echo "Step 3: Creating indexes..."
execute_sql "$SCRIPT_DIR/../schema/03_create_indexes.sql" "Index Creation"

echo "Step 4: Creating constraints..."
execute_sql "$SCRIPT_DIR/../schema/04_create_constraints.sql" "Constraint Creation"

echo "Step 5: Creating views..."
execute_sql "$SCRIPT_DIR/../schema/05_create_views.sql" "View Creation"

echo "Step 6: Seeding symptoms..."
execute_sql "$SCRIPT_DIR/../seed_data/01_seed_symptoms.sql" "Symptom Data"

echo "Step 7: Seeding medicines..."
execute_sql "$SCRIPT_DIR/../seed_data/02_seed_medicines.sql" "Medicine Data"

echo "Step 8: Creating symptom-medicine mappings..."
execute_sql "$SCRIPT_DIR/../seed_data/03_seed_mappings.sql" "Mapping Data"

echo "Step 9: Creating symptom combinations..."
execute_sql "$SCRIPT_DIR/../seed_data/04_seed_combinations.sql" "Combination Data"

echo ""
echo "========================================"
echo "Database setup completed successfully!"
echo "========================================"
echo ""
echo "Database: $DB_NAME"
echo "Tables created: 5"
echo "Views created: 4"
echo ""

# Display statistics
mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASSWORD" -e "
USE $DB_NAME;
SELECT 'Symptoms' AS table_name, COUNT(*) AS count FROM symptoms
UNION ALL
SELECT 'Medicines', COUNT(*) FROM medicines
UNION ALL
SELECT 'Mappings', COUNT(*) FROM symptom_medicine_mappings
UNION ALL
SELECT 'Combinations', COUNT(*) FROM symptom_combinations;
"

echo ""
echo "Ready to connect! Connection string:"
echo "mysql+pymysql://$DB_USER:****@$DB_HOST:3306/$DB_NAME"
```

### backup_database.sh - Backup Script

```bash
#!/bin/bash

# Database Backup Script

DB_NAME="healthcare_db"
BACKUP_DIR="$HOME/db_backups"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_backup_$TIMESTAMP.sql"

# Create backup directory if it doesn't exist
mkdir -p "$BACKUP_DIR"

echo "Creating backup..."
mysqldump -u root -p "$DB_NAME" > "$BACKUP_FILE"

if [ $? -eq 0 ]; then
    echo "✓ Backup created successfully: $BACKUP_FILE"
    
    # Compress backup
    gzip "$BACKUP_FILE"
    echo "✓ Backup compressed: ${BACKUP_FILE}.gz"
    
    # Keep only last 7 backups
    cd "$BACKUP_DIR"
    ls -t ${DB_NAME}_backup_*.sql.gz | tail -n +8 | xargs -r rm
    echo "✓ Old backups cleaned up"
else
    echo "✗ Backup failed"
    exit 1
fi
```

### performance_check.sql - Performance Monitoring

```sql
-- Database Performance Check Script

USE healthcare_db;

SELECT 
    'Table Statistics' AS section,
    '==================' AS divider;

SELECT 
    TABLE_NAME,
    TABLE_ROWS AS estimated_rows,
    ROUND(DATA_LENGTH / 1024 / 1024, 2) AS data_size_mb,
    ROUND(INDEX_LENGTH / 1024 / 1024, 2) AS index_size_mb,
    ROUND((DATA_LENGTH + INDEX_LENGTH) / 1024 / 1024, 2) AS total_size_mb
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'healthcare_db'
ORDER BY (DATA_LENGTH + INDEX_LENGTH) DESC;

SELECT 
    '' AS blank,
    'Index Usage Statistics' AS section,
    '==================' AS divider;

SELECT 
    TABLE_NAME,
    INDEX_NAME,
    SEQ_IN_INDEX,
    COLUMN_NAME,
    CARDINALITY
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'healthcare_db'
ORDER BY TABLE_NAME, INDEX_NAME, SEQ_IN_INDEX;

SELECT 
    '' AS blank,
    'Sample Queries for Testing' AS section,
    '==================' AS divider;

-- Test query 1: Get root symptoms
EXPLAIN SELECT * FROM symptoms WHERE parent_id IS NULL;

-- Test query 2: Get medicine suggestions
EXPLAIN SELECT 
    m.name,
    sm.confidence_score
FROM symptom_medicine_mappings sm
JOIN medicines m ON sm.medicine_id = m.id
WHERE sm.symptom_id = 1
ORDER BY sm.confidence_score DESC, sm.priority ASC;

-- Test query 3: Check symptom tree depth
SELECT 
    level,
    COUNT(*) AS symptoms_count
FROM symptoms
GROUP BY level
ORDER BY level;
```

---

## Data Dictionary

Create a file `docs/DATA_DICTIONARY.md`:

```markdown
# Data Dictionary

## symptoms

| Column | Type | Null | Description |
|--------|------|------|-------------|
| id | INT | No | Primary key |
| name | VARCHAR(100) | No | Symptom name |
| description | TEXT | Yes | Detailed description |
| parent_id | INT | Yes | Reference to parent symptom |
| level | INT | No | Hierarchy level (1-3) |
| is_terminal | BOOLEAN | No | Can be final selection |
| display_order | INT | No | UI display order |
| created_at | TIMESTAMP | No | Record creation time |
| updated_at | TIMESTAMP | No | Last update time |

## medicines

| Column | Type | Null | Description |
|--------|------|------|-------------|
| id | INT | No | Primary key |
| name | VARCHAR(200) | No | Medicine brand name |
| generic_name | VARCHAR(200) | Yes | Generic/chemical name |
| category | VARCHAR(100) | No | Medicine category |
| description | TEXT | Yes | What it treats |
| dosage_info | TEXT | Yes | Dosage instructions |
| usage_instructions | TEXT | Yes | How to take it |
| warnings | TEXT | Yes | Precautions |
| is_active | BOOLEAN | No | Currently available |
| is_otc | BOOLEAN | No | Over-the-counter |
| created_at | TIMESTAMP | No | Record creation time |
| updated_at | TIMESTAMP | No | Last update time |

## symptom_medicine_mappings

| Column | Type | Null | Description |
|--------|------|------|-------------|
| id | INT | No | Primary key |
| symptom_id | INT | No | Reference to symptom |
| medicine_id | INT | No | Reference to medicine |
| confidence_score | DECIMAL(5,2) | No | 0-100 confidence |
| priority | INT | No | Suggestion priority |
| notes | TEXT | Yes | Why this medicine |
| created_at | TIMESTAMP | No | Record creation time |
| updated_at | TIMESTAMP | No | Last update time |

## symptom_combinations

| Column | Type | Null | Description |
|--------|------|------|-------------|
| id | INT | No | Primary key |
| symptom_ids | TEXT | No | JSON array of IDs |
| condition_name | VARCHAR(200) | No | Condition name |
| description | TEXT | Yes | Condition description |
| confidence_boost | DECIMAL(5,2) | No | Additional confidence |
| created_at | TIMESTAMP | No | Record creation time |
| updated_at | TIMESTAMP | No | Last update time |
```

---

## Learning Resources

### Useful Command

```sql
-- Check database size
SELECT 
    table_schema AS 'Database',
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)'
FROM information_schema.tables
WHERE table_schema = 'healthcare_db';

-- Find unused indexes
SELECT * FROM sys.schema_unused_indexes 
WHERE object_schema = 'healthcare_db';

-- Check table relationships
SELECT 
    TABLE_NAME,
    COLUMN_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'healthcare_db'
AND REFERENCED_TABLE_NAME IS NOT NULL;
```

---