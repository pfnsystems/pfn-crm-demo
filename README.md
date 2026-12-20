# PFN | CRM Workflow Assessment

**Intelligent systems. Engineered for business.**

Independent PFN engineering demonstration using synthetic data only. This is not an external client project or a production system.

## Scope

Assess a fictional CRM pipeline and identify incomplete or overdue records.

A process-assessment example reviews stage validity, ownership, and follow-up timeliness. Priority: resolve incomplete ownership, normalize pipeline stages, then establish explicit follow-up rules. No real CRM data, migrations, or production access.

## Reproduce the checks

Python 3.9+; no external dependencies. Copy the following code into `demo.py` and run `python demo.py`. The tests are built into the example.

```python
"""PFN independent demonstration: synthetic CRM process assessment."""
from datetime import date
import unittest

STAGES = {"new", "qualified", "proposal", "closed"}

def assess(records, as_of):
    findings = []
    for record in records:
        issues = []
        if record.get("stage") not in STAGES:
            issues.append("invalid stage")
        if not record.get("owner"):
            issues.append("missing owner")
        if record.get("stage") != "closed":
            try:
                due = date.fromisoformat(record.get("follow_up", ""))
                if due < as_of:
                    issues.append("overdue follow-up")
            except (ValueError, TypeError):
                issues.append("missing or invalid follow-up")
        if issues:
            findings.append({"id": record.get("id"), "issues": issues})
    return findings

class CRMChecks(unittest.TestCase):
    def test_overdue(self):
        result = assess([{"id":"A","stage":"new","owner":"Team A","follow_up":"2026-01-01"}], date(2026,1,2))
        self.assertEqual(result, [{"id":"A","issues":["overdue follow-up"]}])
    def test_missing_owner(self):
        result = assess([{"id":"B","stage":"closed"}], date(2026,1,2))
        self.assertEqual(result[0]["issues"], ["missing owner"])
    def test_closed_no_followup(self):
        self.assertEqual(assess([{"id":"C","stage":"closed","owner":"Team B"}], date(2026,1,2)), [])
    def test_invalid_stage(self):
        result = assess([{"id":"D","stage":"unknown","owner":"Team A"}], date(2026,1,2))
        self.assertEqual(result[0]["issues"], ["invalid stage","missing or invalid follow-up"])

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

## Verification

4 local automated checks passed prior to publication. These are limited functional checks, not independent certification.

[PFN commercial services](https://contra.com/poet_family_networks_ll_gksyt73n/services) | [PFN GitHub profile](https://github.com/pfnsystems)
