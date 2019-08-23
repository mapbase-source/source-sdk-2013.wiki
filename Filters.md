<p align="center">
<img src="https://lh3.googleusercontent.com/u/0/d/1AjahRCWXDhhfoPEnfYPolyiOtmG_c4vx=w1680-h907-iv1" width="96"/>
<img src="https://lh3.googleusercontent.com/u/0/d/1ze_Ao4RgAyTNqKREGstLAe4S3l0rYY_H=w1680-h907-iv1" width="96"/>
<img src="https://lh3.googleusercontent.com/u/0/d/1wAgr5KrvmuJ23n5qjshLMQW3wfBG8XP4=w1680-h907-iv1" width="96"/>
<img src="https://lh3.googleusercontent.com/u/0/d/17wiOcfTewzzQA5cb4dupIH404yW-RFNh=w1680-h907-iv1" width="96"/>
</p>

A filter is a type of entity that holds a set of rules that other entities can use to determine behaviors, like a `trigger_once` using a `filter_activator_name` that only allows an entity with the name "cow" to pass it. [Click here for more information on filters in Source.](https://developer.valvesoftware.com/wiki/Category:Filters)

In Mapbase, all filters have been given the following new I/O/KV:

**Inputs**
* **TestEntity** `<ehandle>` - Tests the filter against the specified entity and fires OnPass or OnFail based on the result. *(TestActivator only uses the activator)*
* **SetField** `<any>` - Sets this filter's primary testing criteria. (e.g. the name to test against the activator)

**KeyValues**
* **Pass caller when tested** `<boolean>` - When tested with TestActivator or TestEntity, this causes the OnPass and OnFail outputs to use the entity that called the test as the caller instead of the filter itself.

---

### New filters

Mapbase adds several new filters so mappers could test more conditions:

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

---

### Redirect filters

<p align="left">
<img src="https://lh3.googleusercontent.com/u/0/d/1CW6PNy5cD7fhYsSllqkGBsNMD-6FNO1f=w1680-h907-iv1" width="96"/>
</p>

**Redirect filters** are a new "class" of filters that take a separate entity from the activator and pass it to another filter. For example, a `trigger_once` using a `filter_redirect_weapon` gets the activator's weapon and passes it to a `filter_activator_class`, which checks if it's a `weapon_pistol`.

Here's a list of the standard redirect filters introduced in Mapbase:

|	Name		|	Description		|
|:-------------:|:-------------|
| filter_redirect_weapon	| Redirects the activator's weapon. *(as a damage filter, this gets the weapon used in the damage)* |
| filter_redirect_owner	| Redirects the activator's owner entity. |
| filter_redirect_inflictor	| As a damage filter, this redirects the inflictor of the damage, e.g. a grenade after an explosion. (filters normally use the attacker) |

---

### Damage manipulators

<p align="left">
<img src="https://lh3.googleusercontent.com/u/0/d/1dYTS4NZbpiUjn9aS2ZuNR3EWMWScqPwz=w1680-h907-iv1" width="96"/>
<img src="https://lh3.googleusercontent.com/u/0/d/1XjE4q5unGNzsTXWK_i32dyY8G0PjTaZg=w1680-h907-iv1" width="96"/>
<img src="https://lh3.googleusercontent.com/u/0/d/1cdPRu5Vsa2H5f9Tbusu3pJTJC6Z3qqxO=w1680-h907-iv1" width="96"/>
</p>

**Damage manipulators** are a family of filters designed to be used as damage filters, directly manipulating or operating with damage in some way. They don't actually filter anything themselves, but they can use a "secondary filter" to act as an actual damage filter or to control their behavior.

4 of these entities exist in Mapbase:

|	Name		|	Description		|
|:-------------:|:-------------|
| filter_damage_transfer	| Causes damage taken by entities using this filter to transfer to a different entity, or a set of entities. |
| filter_damage_mod	| Modifies damage taken by entities using this filter. |
| filter_damage_logic	| Fires outputs with damage parameters whenever an entity using this filter takes damage. |
| filter_blood_control	| Controls whether blood can be emitted when an entity using this filter takes damage. *(does not affect actual damage on its own)* |