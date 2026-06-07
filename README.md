# Xiaobei 0979A Workbench Visible UI Placement Repair Scope Review

This review area contains `0979A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_PLACEMENT_REPAIR_SCOPE_CONTRACT`.

0979A does not modify the Workbench. It opens only the scope for a future placement repair patch candidate because 0978 found that the recommendation DOM exists but is not visible in the first viewport screenshot.

## Validation

```powershell
python -m py_compile scripts/validate_template_preference_workbench_visible_ui_placement_repair_scope_contract_0979A.py
python scripts/validate_template_preference_workbench_visible_ui_placement_repair_scope_contract_0979A.py --root . --external-dir reports/0979A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_PLACEMENT_REPAIR_SCOPE_CONTRACT_20260607_100824
```

Expected marker:

```text
ALL_0979A_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_PLACEMENT_REPAIR_SCOPE_CONTRACT_CHECKS_OK
```

## Decision

```text
final_status=CONTRACT_PASS
placement_repair_allowed_now=false
placement_patch_candidate_allowed_next=true
placement_real_apply_allowed_next=false
interaction_enablement_allowed_next=false
next_stage=0979B_TEMPLATE_PREFERENCE_WORKBENCH_VISIBLE_UI_PLACEMENT_REPAIR_PATCH_CANDIDATE_CONTRACT
next_stage_requires_explicit_decision=true
```
