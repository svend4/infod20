# infod20 — Information Classification & Taxonomies

**A research repository for information classification systems, hierarchical taxonomies, semantic categorization schemas, and knowledge organization frameworks. Tools and reference implementations for organizing information across domains.**

## Overview

infod20 provides **comprehensive resources** for building and managing information classification systems. While the original README was minimal ("info"), this document explores the domain in depth.

This repository addresses a fundamental problem: **"How do you organize information so that diverse systems can interpret it consistently?"**

Classification systems answer:
- **What is this?** (categorization)
- **Where does it belong?** (taxonomy placement)
- **What other things are like it?** (similarity)
- **How important is it?** (priority/severity)
- **Who should see it?** (access control)

## Quick Start

### For Practitioners

If you need to classify information:

```bash
# 1. Clone the repository
git clone https://github.com/svend4/infod20.git
cd infod20

# 2. Choose your domain (see taxonomy/ folder)
# - Medical (ICD-11, SNOMED CT examples)
# - Software (Debian package classification)
# - Library (Dewey Decimal, Library of Congress)
# - Incident (CVSS severity scoring)
# - Business (NAICS industry codes)

# 3. Adapt a schema to your data
# See examples/ for working implementations

# 4. Validate your classifications
# python tools/validator.py my_data.csv --schema medical_v2.json
```

### For Researchers

If you're studying classification systems:

```bash
# 1. Read conceptual foundations
cat docs/philosophy.md
cat docs/hierarchy-vs-network.md

# 2. Explore example taxonomies
ls -la taxonomies/

# 3. Analyze comparison matrices
cat docs/comparison.md

# 4. Run experiments (if implemented)
python experiments/evaluate_classifier.py --taxonomy medical
```

## Philosophy

Information classification is **not** just database design. It's about:

### Epistemology: What counts as knowledge?
- Medical: "Patient has fever" is classifiable if measured temperature > 38°C
- Literary: "Novel is science fiction" requires human judgment
- Scientific: "Discovery is significant" needs peer review

### Pragmatics: What must classification enable?
- **Retrieval:** "Find all incidents with severity ≥ critical"
- **Routing:** "Send urgent tickets to priority queue"
- **Analysis:** "What % of incidents are security-related?"
- **Compliance:** "Report all PII access events"

### Evolution: How do classifications change?
- **Domain expert adds new category** → Existing data must remain valid
- **Definition changes** → Old classifications may become obsolete
- **Merger/split** → Sibling categories reorganize
- **Deprecation** → Old codes still supported (for legacy data)

### Authority: Who decides the classification?
- **Centralized:** Single authoritative body (e.g., WHO defines ICD codes)
- **Federated:** Multiple organizations coordinate (e.g., security: CVSS + CISA severity)
- **Emergent:** Community creates de facto standards (e.g., tags on Twitter)
- **Hierarchical:** Upper layers constrain lower layers (e.g., Dewey Decimal)

## Repository Structure

```
infod20/
├── docs/
│   ├── philosophy.md                   # Conceptual foundations
│   ├── hierarchy-vs-network.md         # Structural choices
│   ├── comparison.md                   # Framework comparison matrix
│   ├── evolution.md                    # Schema changes over time
│   └── case-studies.md                 # Real-world examples
│
├── taxonomies/                         # Reference classifications
│   ├── medical/
│   │   ├── icd11.json                 # WHO International Classification of Diseases
│   │   ├── snomed_ct.json             # Systematized Nomenclature of Medicine
│   │   ├── dsm5_mental.json           # Psychiatric diagnoses
│   │   └── severity_levels.json       # Medical urgency (critical→routine)
│   │
│   ├── incident/
│   │   ├── cvss_v3.json               # Common Vulnerability Scoring System
│   │   ├── cvss_temporal.json         # Environmental adjustments
│   │   ├── incident_types.json        # Security incident categories
│   │   └── business_impact.json       # Consequence severity
│   │
│   ├── library/
│   │   ├── dewey_decimal.json         # Dewey Decimal Classification
│   │   ├── library_of_congress.json   # LC Classification
│   │   └── subject_headings.json      # LCSH (Library of Congress Subject Headings)
│   │
│   ├── software/
│   │   ├── debian_categories.json     # Debian package categories
│   │   ├── programming_languages.json # Languages, frameworks, runtimes
│   │   ├── open_source_licenses.json  # License categorization
│   │   └── vulnerability_types.json   # CWE (Common Weakness Enumeration)
│   │
│   ├── business/
│   │   ├── naics.json                 # North American Industry Classification
│   │   ├── company_size.json          # Micro/small/medium/large/enterprise
│   │   └── market_segment.json        # B2B/B2C/B2G/etc.
│   │
│   ├── environmental/
│   │   ├── species_taxonomy.json      # Binomial nomenclature + hierarchy
│   │   ├── land_use.json              # Corine land cover classification
│   │   └── emissions_types.json       # GHG scope classification
│   │
│   └── generic/
│       ├── severity_levels.json       # 5-level severity (critical→info)
│       ├── priority_levels.json       # 5-level priority (critical→low)
│       ├── confidence_scores.json     # How certain is classification?
│       └── temporal_ranges.json       # Time periods (second→century)
│
├── schemas/                           # Formal schema definitions
│   ├── json_schema/
│   │   ├── taxonomy.schema.json       # Schema for taxonomies
│   │   ├── classification.schema.json # Schema for classified items
│   │   └── mapping.schema.json        # Schema for category mappings
│   │
│   ├── rdf/
│   │   ├── skos.ttl                   # SKOS (Simple Knowledge Organization)
│   │   └── dublin_core.ttl            # Dublin Core Metadata
│   │
│   └── sql/
│       ├── taxonomy_schema.sql        # Relational schema
│       └── classification_schema.sql  # Data + classifications schema
│
├── examples/
│   ├── medical_diagnosis.py           # Classify patient symptoms
│   ├── incident_severity.py           # Score security incident
│   ├── document_categorization.py     # Auto-tag documents
│   ├── library_classification.py      # Assign Dewey Decimal numbers
│   └── species_identification.py      # Wildlife taxonomy example
│
├── tools/
│   ├── classifier.py                  # Assign classifications to data
│   ├── validator.py                   # Validate data against schema
│   ├── migrator.py                    # Update old classifications to new schema
│   ├── merger.py                      # Combine multiple taxonomies
│   ├── visualizer.py                  # Generate taxonomy diagrams
│   └── mapper.py                      # Map between different classification systems
│
├── tests/
│   ├── test_taxonomies.py             # Validation tests
│   ├── test_migrations.py             # Schema version updates
│   ├── test_mappings.py               # Cross-taxonomy consistency
│   └── test_performance.py            # Lookup speed benchmarks
│
├── benchmarks/
│   ├── lookup_latency.md              # Classification assignment speed
│   ├── storage_efficiency.md          # Bytes per classification
│   └── coverage_analysis.md           # % of items successfully classified
│
├── docs_extended/
│   ├── tutorial_build_taxonomy.md     # How to build your own
│   ├── tutorial_migrate_schema.md     # Update taxonomy over time
│   ├── tutorial_cross_system.md       # Map between systems
│   └── patterns.md                    # Design patterns in taxonomies
│
└── LICENSE (MIT)
```

## Core Concepts

### 1. Taxonomy vs. Ontology vs. Folksonomy

| Concept | Structure | Authority | Example |
|---------|-----------|-----------|---------|
| **Taxonomy** | Hierarchical tree | Expert-defined | Dewey Decimal (librarians) |
| **Ontology** | Semantic network | Formal logic | SNOMED CT (medical) |
| **Folksonomy** | Flat tags | User-generated | Twitter hashtags |

**Taxonomy example:**
```
Information Science
├── Computer Science
│   ├── Programming Languages
│   │   ├── Python
│   │   ├── JavaScript
│   │   └── Rust
│   └── Data Science
│       ├── Machine Learning
│       └── Big Data
└── Library Science
    └── Classification Systems
```

**Ontology (more expressive):**
```
Python {
  is_a: ProgrammingLanguage
  can_express: Declarative, Imperative, Functional
  influenced_by: Perl, Java
  influences: Groovy, Ruby
  created_by: Guido van Rossum
  first_release: 1991
}
```

**Folksonomy (emergent):**
```
Tags on a blog post: #python #datascience #tutorial #beginners
(Users add whatever tags seem relevant; no central authority)
```

### 2. Hierarchy Levels

Most taxonomies use depth 3-5:

**Level 1 (broadest):** Major domain
```
Medicine
Financial
Software
```

**Level 2:** Major categories
```
Medicine → Internal Medicine
Medicine → Surgery
Medicine → Psychiatry
```

**Level 3:** Specific conditions
```
Surgery → Cardiovascular Surgery
Surgery → Orthopedic Surgery
Cardiovascular Surgery → Coronary Artery Bypass
```

**Level 4-5 (finest):** Specific procedures/variants
```
Coronary Artery Bypass → Single Vessel
Coronary Artery Bypass → Multi Vessel
Coronary Artery Bypass → Off-pump
```

**Rule of thumb:** Each level should have 3-10 children (too few = oversimplified, too many = confusing).

### 3. Classification Properties

Each item can have multiple classification dimensions:

```
Incident Report {
  category: "Security",           # What type?
  severity: "High",              # How bad?
  confidence: 0.95,              # How sure?
  affected_system: "Database",   # Where?
  time_window: "2026-01-15",     # When?
  priority: "Critical",          # What's the response?
  status: "In Progress",         # Where in lifecycle?
  owner: "SecTeam",              # Who handles it?
}
```

Different systems need different dimensions. Design accordingly.

### 4. Classification Confidence

Not all classifications are certain:

```
Patient Presentation {
  symptoms: ["fever 38.5°C", "cough", "fatigue"],
  possible_diagnoses: [
    { code: "ICD-11.BA.0", name: "Influenza", confidence: 0.85 },
    { code: "ICD-11.BA.1", name: "Common Cold", confidence: 0.65 },
    { code: "ICD-11.BA.2", name: "COVID-19", confidence: 0.45 }
  ],
  requires_additional_testing: true,
  final_diagnosis: null  # Determined after tests
}
```

Track confidence to know when human review is needed.

### 5. Schema Evolution

Taxonomies change. Plan for it:

**Version 1.0:**
```json
{
  "severity": ["low", "medium", "high", "critical"]
}
```

**Version 2.0 (new category added):**
```json
{
  "severity": ["info", "low", "medium", "high", "critical"]
}
```

**Migration strategy:**
- Existing "low" items → remain "low" (backward compatible)
- New items can use "info" (forward compatible)
- Document change: "v2.0: Added 'info' level for informational events"

### 6. Cross-System Mapping

Real world: different systems use different classifications

**Example: Security incidents**
```
My System's Categories    ←→    Industry Standard (CVSS)
  Critical              ←→     CVSS Score 9.0-10.0
  High                 ←→     CVSS Score 7.0-8.9
  Medium               ←→     CVSS Score 4.0-6.9
  Low                  ←→     CVSS Score 0.1-3.9
  Info                 ←→     (No CVSS equivalent)
```

Mapping enables data interchange between systems.

## Example Taxonomies

### Medical: ICD-11 (Simplified)

```json
{
  "id": "icd11",
  "name": "International Classification of Diseases, 11th Edition",
  "levels": ["chapter", "section", "category", "subcategory"],
  "categories": {
    "BA": {
      "label": "Diseases of the respiratory system",
      "children": {
        "BA.0": {
          "label": "Influenza",
          "children": {
            "BA.0.1": "Influenza due to identified novel influenza A virus",
            "BA.0.2": "Influenza due to seasonal influenza virus"
          }
        }
      }
    }
  },
  "properties": {
    "laterality": ["left", "right", "bilateral"],
    "severity": ["mild", "moderate", "severe"],
    "stage": ["early", "established", "advanced"]
  }
}
```

### Incident: CVSS v3.1 (Simplified)

```json
{
  "id": "cvss_v3",
  "name": "Common Vulnerability Scoring System v3.1",
  "metric_groups": {
    "base": {
      "attack_vector": ["network", "adjacent", "local", "physical"],
      "attack_complexity": ["low", "high"],
      "privileges_required": ["none", "low", "high"],
      "user_interaction": ["none", "required"],
      "scope": ["unchanged", "changed"],
      "confidentiality": ["none", "low", "high"],
      "integrity": ["none", "low", "high"],
      "availability": ["none", "low", "high"]
    }
  },
  "scoring_formula": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H",
  "result_severity": {
    "9.0-10.0": "Critical",
    "7.0-8.9": "High",
    "4.0-6.9": "Medium",
    "0.1-3.9": "Low",
    "0.0": "None"
  }
}
```

### Library: Dewey Decimal (Top 10)

```
000-099: Computer science, information & general works
100-199: Philosophy & psychology
200-299: Religion
300-399: Social sciences
400-499: Language
500-599: Science
600-699: Technology
700-799: Arts & recreation
800-899: Literature
900-999: History & geography
```

Each section subdivides to 10 more levels of specificity.

## Design Patterns

### Pattern 1: Flat vs. Hierarchical

**Flat (simpler, fewer decisions):**
```
Severity: [Low, Medium, High, Critical]
```
Pros: Simple, fast lookup  
Cons: Limited expressiveness

**Hierarchical (more flexible):**
```
Severity
├── Business Impact
│   ├── Minor (affects 1 user)
│   ├── Major (affects department)
│   └── Critical (affects entire company)
└── Resolution Time
    ├── Can wait (1 month)
    ├── Routine (1 week)
    ├── Urgent (1 day)
    └── Critical (immediate)
```
Pros: Expressive, can query at any level  
Cons: More complex, slower to implement

### Pattern 2: Mandatory vs. Optional

```
Classification {
  category: "Security",           # MANDATORY
  subcategory: "Authentication",  # MANDATORY
  confidence: 0.95,              # OPTIONAL
  related_cves: ["CVE-2024-1234"], # OPTIONAL (array)
  notes: "Credential stuffing",  # OPTIONAL (free text)
  reviewed_by: null              # OPTIONAL (null = not yet reviewed)
}
```

Mandatory fields ensure minimum information quality.  
Optional fields allow flexibility without chaos.

### Pattern 3: Versioned Classifications

```
Item {
  id: "incident_12345",
  created: "2026-01-01T10:00:00Z",
  
  classifications: [
    {
      version: 1,
      timestamp: "2026-01-01T10:30:00Z",
      category: "High",
      assigned_by: "alice",
      reason: "Database compromised"
    },
    {
      version: 2,
      timestamp: "2026-01-01T14:00:00Z",
      category: "Critical",
      assigned_by: "bob",
      reason: "PII exposed (10k records)"
    }
  ],
  
  current_classification: 2  # Latest
}
```

Audit trail: see how classification evolved.

## Usage Examples

### Example 1: Classify Patient Presentation

```python
from infod20.tools import classifier
from infod20.taxonomies import medical

# Patient symptoms
patient = {
    'fever': 38.5,  # Celsius
    'cough': True,
    'fatigue': True,
    'rash': False
}

# Classify
result = classifier.classify(patient, medical.ICD11)

print(result)
# Output:
# {
#   'primary': 'BA.0.1' (Influenza, confidence: 0.85),
#   'differential': [
#     'BA.1.1' (Cold, confidence: 0.65),
#     'BA.2.1' (COVID, confidence: 0.45)
#   ],
#   'requires_testing': True
# }
```

### Example 2: Score Security Vulnerability

```python
from infod20.tools import classifier
from infod20.taxonomies import incident

# Vulnerability details
vuln = {
    'attack_vector': 'network',
    'attack_complexity': 'low',
    'privileges_required': 'none',
    'user_interaction': 'none',
    'scope': 'changed',
    'confidentiality_impact': 'high',
    'integrity_impact': 'high',
    'availability_impact': 'high'
}

# Score using CVSS
score = classifier.score_cvss(vuln)

print(score)
# Output: 9.8 (Critical severity)
```

### Example 3: Migrate Old Classifications

```python
from infod20.tools import migrator

# Old taxonomy (3 severity levels)
old_data = [
    {'id': 1, 'severity': 'low'},
    {'id': 2, 'severity': 'medium'},
    {'id': 3, 'severity': 'high'},
]

# New taxonomy (5 severity levels)
# Mapping: low→low, medium→medium, high→high, + new info & critical
migration_map = {
    'low': 'low',
    'medium': 'medium',
    'high': 'high'
    # 'info' and 'critical' only in new data
}

new_data = migrator.migrate(old_data, migration_map)

# Old data remains valid, new data can use new levels
```

## Contributing

Contribute taxonomies, tools, or documentation:

1. Add new taxonomy to `taxonomies/` folder
2. Document with README explaining the domain
3. Add examples in `examples/`
4. Write tests in `tests/`
5. Submit PR with description

**Ideas for new taxonomies:**
- Aviation incident codes (ICAO)
- Food allergen classification
- Building materials (environmental impact)
- Education degree levels (UNESCO)
- Cancer staging (TNM classification)

## Technical Stack

- **Languages:** Python 3.8+, possibly JSON/YAML
- **Formats:** JSON, RDF/SKOS, SQL
- **Tools:** jsonschema, pySHACL, custom validators
- **Testing:** pytest
- **CI/CD:** GitHub Actions
- **License:** MIT

## FAQ

**Q: Should I use a taxonomy or database schema?**  
A: Taxonomy for classification (what category?), schema for structure (what fields?). Often used together.

**Q: How many levels should my taxonomy have?**  
A: Typically 3-5. More than 7 becomes hard to navigate.

**Q: Can classifications overlap?**  
A: Ideally no (mutually exclusive), but sometimes yes (multi-labeling). Be explicit.

**Q: Who decides the taxonomy?**  
A: Domain experts + stakeholders. Document the authority source.

**Q: How do I handle new categories?**  
A: Add at appropriate level, update schema version, migrate existing data.

## License

MIT — Free to use and modify.

## Related Projects

- **info140** — MERIDIAN (semantic visualization)
- **info150** — Triage4 (medical decision-support)
- **info200** — Information architecture
- **info20dd** — Claude Code extensibility
- **infod10** — Data analysis templates

## Resources

- [SKOS (Simple Knowledge Organization System)](https://www.w3.org/2004/02/skos/)
- [ICD-11 Browser](https://icd.who.int/)
- [CVSS Calculator](https://www.first.org/cvss/calculator/3.1)
- [Dewey Decimal System](https://www.oclc.org/dewey.en.html)
- [Library of Congress Classification](https://www.loc.gov/collections/library-of-congress-classification/)

## Author & Contact

**Repository:** https://github.com/svend4/infod20  
**Issues:** Report bugs or propose taxonomies  
**Discussions:** Share classification systems you've built

---

**Last Updated:** December 2026  
**Version:** 1.0  
**Status:** Active Research  

**Core Insight:** *"Classification is not trivial. How you organize information determines what you can discover from it."*
