A filter is a type of entity that normally holds a set of rules that other entities can use to determine behaviors, like a `trigger_once` using a `filter_activator_name` that only allows an entity with the name "cow" to pass it. [Click here for more information on filters in Source.](https://developer.valvesoftware.com/wiki/Category:Filters)

In Mapbase, all filters have been given the following new I/O/KV:

**Inputs**
* **TestEntity** `<ehandle>` - Tests the filter against the specified entity and fires OnPass or OnFail based on the result. *(TestActivator only uses the activator)*
* **SetField** `<any>` - Sets this filter's primary testing criteria. (e.g. the name to test against the activator)

**KeyValues**
* **Pass caller when tested** `<boolean>` - When tested with TestActivator or TestEntity, this causes the OnPass and OnFail outputs to use the entity that called the test as the caller instead of the filter itself.

---

### New filters

In Mapbase, a large number of standard filters have been added so mappers could test more conditions:

|	Name		|	Description		|
|:-------------:|:-------------|
| filter_activator_model	| Filters an entity by its model's name. This entity already exists in all games starting with Left 4 Dead, but Mapbase adds the option to filter by skin and supports matchers. |
| filter_activator_context	| Filters an entity by its response contexts. This entity already exists in all games starting with Left 4 Dead, but Mapbase allows for multiple contexts to be used at once and supports matchers. |
| filter_activator_squad	| Filters an NPC by its squad name, with the option to deny silent members. (enemy finders, vital allies in player_squad, etc.) |
| filter_activator_hintgroup	| Filters an NPC by its hint group, with the option to filter Hint Limit Nav. |
| filter_activator_keyfield	| Filters an entity by its keyvalues, serving as an extension of logic_keyfield. |
| filter_activator_relationship	| Filters an entity by its relationship to a target, or vice versa. |
| filter_activator_classify	| Filters an entity by its `Classify()` class. (e.g. `CLASS_PLAYER_ALLY`) |
| filter_activator_criteria	| Filters an entity by its response criteria normally used in the response system. |
| filter_activator_involume	| Filters an entity by whether it's inside of a target entity's volume. (e.g. a trigger) |
| filter_activator_surfacedata	| Filters an entity by its surface data. (e.g. whether it's made of wood) |

Some of these filters have their own icons. (TODO: Show them here?)

---

### Redirect filters

"Redirect" filters are a new type of filter that takes a separate entity from the activator and passes it to another filter. For example, `filter_redirect_weapon` gets the activator's weapon and could pass it to a different filter, which then treats the weapon as the activator.

Here's a list of the standard redirect filters introduced in Mapbase:

|	Name		|	Description		|
|:-------------:|:-------------|
| filter_redirect_weapon	| Redirects the activator's weapon. *(as a damage filter, this gets the weapon used in the damage)* |
| filter_redirect_owner	| Redirects the activator's owner entity. |
| filter_redirect_inflictor	| As a damage filter, this redirects the inflictor of the damage, e.g. a grenade after an explosion. (filters normally use the attacker) |

---

### Damage manipulators