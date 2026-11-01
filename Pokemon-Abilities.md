# Ability Editor

## How it Works

Before editing abilities, it helps to understand how they work in battle. The game uses an event system: events occur when a Pokémon enters battle, damage is calculated, a turn ends, and at other points. An ability’s handlers tell the game which events it responds to. Those handlers check whether their requirements are met before applying an effect.

Pokeweb lets you build abilities from reusable effects and conditions. Effects include things like stat multipliers, healing, status effects, and stat-stage changes. Conditions describe requirements such as weather, remaining HP, or Pokémon type. 

You can import templates based on supported Gen 5 abilities and a selection of Gen 6–9 abilities. Some templates use individual primitives; others reuse native ability handlers with adjustable parameters. 

You can combine effects and adjust the numbers, types, statuses, weather, and other parameters exposed by their controls. All edited abilities run through one shared module installed in the ROM.

To start, click Add ability, or select an existing ability. Import Effect Template adds a template’s effects and conditions to your current draft. Adjust the controls, then apply your changes.

## Example

Here we will go through an example of implementing a custom ability Snow Lover: "While in hail, user gains doubled speed, attack, takes no hail damage, and causes freeze on hit". 

First to remove hail damage, we add the "Weather Immunity" primitive 
<img width="895" height="116" alt="Screenshot 2026-10-31 at 10 34 25 PM" src="https://github.com/user-attachments/assets/0dd508d3-1241-4602-b397-d241c363be63" />

Next to double attack, you can 2 "Stat multiplier in weather" primitives 
<img width="894" height="226" alt="Screenshot 2026-10-31 at 10 36 43 PM" src="https://github.com/user-attachments/assets/8c0e828f-2f6e-49f4-b54d-8375a55e164d" />

Set the multiplers to 2, the stats to attack and speed, and the weather to Hail

For the freeze on hit effect, we can copy and edit the effect from a similar ability like Poison Touch. By now, we'll have something like this
<img width="909" height="464" alt="Screenshot 2026-10-31 at 10 47 06 PM" src="https://github.com/user-attachments/assets/be675db7-059c-4597-94f6-ccd8a4232d7d" />

Now we need to add an activation condition. Currently, the two stat raising primitives already only trigger when in Hail, but for the freeze on hit effect, we need to gate it behind being in hail weather. To do this, click "+ Condition", and set the condition to "Weather" "is" "Hail".

<img width="898" height="107" alt="Screenshot 2026-10-31 at 10 50 56 PM" src="https://github.com/user-attachments/assets/fb31ab05-31f9-4397-9548-e4239686a172" />

After you hit "Apply Ability" your new ability is saved and you can start assigning it to pokemon


