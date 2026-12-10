---
name: lead-lookup
description: Finds buyers, sellers and past clients in Follow Up Boss, Lofty, Sierra Interactive, Wise Agent or Rex through Zapier and updates the record with a note, task, tag or stage, or adds new leads to Follow Up Boss, Lofty or kvCORE. Use when the user says "find Jane in Follow Up Boss", "log the showing", "add a note to", "set a follow-up with", "add these open house buyers as leads", or names a client and wants their record updated.
---

# Lead lookup and update

If Zapier's tools are missing, or the only ones listed are `authenticate` and `complete_authentication`, Zapier isn't connected yet. Follow step 0 of `real-estate-setup` first, then come back to this request.

1. **Pick the CRM.** Call `list_zapier_connections`. If more than one real estate CRM is connected, ask which one. If none is, hand off to the `real-estate-setup` skill.
2. **Find the person** with the CRM's own tool: `follow_up_boss_find_a_contact`, `lofty_find_record`, `sierra_interactive_find_lead`, `wise_agent_crm_get_lead_by_email`, `rex_search_for_full_contact` or `bonzo_find_prospect`. For another CRM, enable its find action with `enable_zapier_action` and run it with `execute_zapier_read_action`. If several people match, list them (name, email, stage, last activity) and ask which one.
3. **Confirm the change.** Show exactly what you'll write: the note text, the task and its due date, the tag, or the new stage. Wait for a yes.
4. **Write it**, then confirm with the record link or ID. In Follow Up Boss, use `follow_up_boss_create_note`, `follow_up_boss_create_task`, `follow_up_boss_add_tags_to_a_contact`, `follow_up_boss_change_stage_of_a_contact` or `follow_up_boss_update_contact`. In another CRM, enable the matching action and run it with `execute_zapier_write_action`.

## Adding several leads at once

For a list such as open house sign-ins, check each person against the CRM first. Create only the new ones and report two lists: added, and already in the CRM. Add them with `follow_up_boss_create_contact_without_triggering_a`, `lofty_create_lead`, `kvcore_create_contact_post` or `keller_williams_command_create_contact_or_lead`. The Follow Up Boss tool adds contacts without starting action plans; if the user wants action plans to start, enable Follow Up Boss's standard create action with `enable_zapier_action` instead.

## When it repeats

If the user logs every showing or open house this way, offer to make it automatic. Use `search_triggers` to find the event that starts it, then build the workflow the same way the `speed-to-lead` skill does.

Never invent CRM fields. If an action needs a field you don't have, ask for it.
