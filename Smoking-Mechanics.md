## Introduction

Cigarette mod existed for years in TLD though it was more like a re-textured food mod with few buffs
> Cigarettes used to be **Eaten** in the past

So I decided to take over the mod and basically re-work the whole concept completely.

Cigarettes are now actually being **smoked** instead of being eaten.
Lighting a cigarette now requires matches or fire striker. Cigarettes are quite common across GBI but they're not renewable.
Most of the cigarette variants were removed, only 2 remain.
Instead of basic buffs cigarettes have they're own tracking system with various afflictions and a buff.

## Usage - Video

https://github.com/user-attachments/assets/3c206440-0db5-4d32-9533-6853000be7c3
> There's a small chance for the player character to cough after smoking a cigarette.

## Custom Afflictions

### Nicotine Boost - buff

Description:
> Nicotine from the cigarettes has increased your focus. Fatigue increases slightly slower and your feels like temperature has been slightly increased.

- Nicotine boost is a buff received after smoking a cigarette.

**Effects:**

||            
| - |
| Duration: **4 Hours** `(Can be changed in Mod Settings)`| 
| Reduced Crafting Time by: **25%**|
| Reduced Repair Time by: **25%**|
| Reduced Break Down Time by: **25%**|
| Reduced Carcass Harvesting Time by: **25%**|    
| Reduced Overall Recoil by: **~25%**| 
| Slower fatigue increase by: **25%**| 
| Extra body temperature: **2°C**|
| ****Disables Shivering**** while freezing and aiming down weapons|

### Nicotine Addiction - Risk

Description:
> Cigarettes taste a little too good. The positive effects of cigarettes have significantly increased.

- Nicotine boost is a risk affliction received after smoking a certain amount of cigarettes in a `30 day` time window.
- **If player smokes more than 6 cigarettes in a single day, risk triggers immediately**
- This affliction is harmless by itself, there's no negative effect on players health

- Addiction risk increases by `5%` for every cigarette smoked while active and decreases by `5% every day` if player did not smoke a cigarette.
- Addiction risk takes `7 days to cure` 
 > Smoking resets this timer.
- Addiction risk boosts the effect of Nicotine boost when both afflictions are active

**Effects:**

|Addiction Risk + Nicotine boost effects|            
| - |
| Same as Nicotine boost plus:| 
| Reduced Crafting Time by: **35%**|
| Reduced Repair Time by: **35%**|  
| Reduced Break Down Time by: **35%**|
| Reduced Carcass Harvesting Time by: **35%**|  
| Reduced Overall Recoil by: **~35%**|
| Slower fatigue increase by: **50%**| 
| Extra body temperature: **3°C**|

### Nicotine Addiction - Affliction

Description:
> Excessive smoking made you addicted to nicotine. You can hardly focus on anything and experience insomnia. Smoking can temporarily ease the negative effects of the addiction.

- Player has gotten addicted to nicotine and can't function without it properly
- Crafting takes much longer, fatigue increases significantly faster, insomnia is also likely to occur and smoking temporarily cures the negative symptoms, but it won't give the usual boost in statistics.

**Effects:**

|Nicotine Addiction|            
| - |
| | 
| Increased Crafting Time by: **50%**| 
| Increased Repair Time by: **50%**|
| Increased Break Down Time by: **50%**|
| Increased Carcass Harvesting Time by: **50%**|
| Smoking no longer removes shivering while freezing| 
| Faster fatigue increase by: **50%**| 
| Lower body temperature: **-3°C**|
| Increased weapon sway|
| `25% chance` to receive insomnia affliction every `48 hours`|

### Lung Damage - Affliction

Description:
> All that neglect has caught up with you. Smoking has left permanent scars on your body, was it really worth it?

- If player continues smoking even through the Addiction affliction, Lung Damage affliction will develop.
- This is a permanent affliction that significantly decreases your mobility and makes weapon handling more difficult.

> Note although player can only have one Lung Damage affliction, they can still get addicted again.

**Effects:**

|Lung Damage|            
| - |
| | 
| Maximum Stamina Decreased by: **33%**| 
| Weapon aiming stamina loss increased by: **50%**| 
| Increased weapon sway by: **A Lot!**| 
| Faster fatigue increase by: **50%**| 
| Increased Stamina drain while climbing by: **~33%**|
| Reduced Maximum condition by: **20%**|

<details>
  <summary>Spoiler - "Easter Egg!"</summary>

### Minor Lung Damage - Affliction

Description:

- Basically a hidden affliction for those who think that they can beat the system. Wrong! no one escapes!

- Minor Lung Damage is a tuned down version of Lung Damage, it's effect are more forgiving though.

- Minor Lung Damage affliction is received once player smokes a certain amount of cigarettes in their lifetime (per save)
  - there is no risk or notification, only way to avoid the affliction is to not smoke at all, at which point you can also just remove the mod. XD
  - Can be replaced by regular Lung Damage (player can't have both minor and regular lung damage at once)
</details>
