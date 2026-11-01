# Ability Editor

## How it Works

Before editing abilities, it may be helpful to know how abilities work in game and how this editor works. There is an ability table in the game that tells the game during which parts of battle, which abilities the game should check for. If the checked ability is present in battle, the game triggers its effects. 

The pokeweb breaks every ability in gen 5 apart into "primitives" and "conditions" and also provides a collection of primitives needed to make simpler gen 6-9 abilities that don't require major game engine changes. Primitives are parts of ability effects like an attack multiplier primitive or a damage reduction primitive. Conditions are things that need to be true for the effect of an ability to happen. 

You are then able to reuse parts of existing abilities, fine tune the numbers, types, status effects, weathers, (basically anything that can be represented cleanly as a number or an ID) and put them back together to form new abilities. 

To start, click "Add Ability" or click an existing ability to edit it.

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


