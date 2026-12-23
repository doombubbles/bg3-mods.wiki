# Death Knight

<!-- excerpt: overview -->

**Death Knight** is a new character class added in this mod adapted from the World of Warcraft class of the same name. I was inspired to create this by [VivaSortiara](https://www.nexusmods.com/baldursgate3/users/187617384)'s [Death Knight Class](https://www.nexusmods.com/baldursgate3/mods/1725) mod. I liked some of their ideas but personally wanted a version that was changed more significantly from WoW to more match the mechanics and vibes of BG3 / DnD 5e Classes. This included things like not having a 0-100 resource like Runic Power, not having direct percentage proc chances, using actual BG3 art style for all the icons, incorporating existing 5e spells, etc.

The end result is a Martial class that can utilize it's unique Rune resource to empower its attacks or to cast powerful spells. It has the most overall similarity with Paladin, Warlock, and Way of the Four Elements Monk.

<img align="right" alt="Death Knight Class Icon" height="150" width="150" src="images/ClassIcons/DeathKnight.png" />

Death Knights use Strength (or Dexterity) for their attacks, and Intelligence for their casting.

<h3>

> "You were raised from death to be a servant of a tyrant Lich, but have broken free and now wield Runic might for your own aims."

</h3>

<!-- /excerpt: overview -->

The Death Knight subclasses are:

<span>
<h3>
<a href='Death-Knight---Blood'>Blood</a>
&nbsp;⋅
<a href='Death-Knight---Frost'>Frost</a>
&nbsp;⋅
<a href='Death-Knight---Unholy'>Unholy</a>
</h3>
</span>

<!-- excerpt: table -->

<table>
  <tbody>
    <tr>
      <th colspan="7"><div align="center">Death Knight Class Progression</div></th>
    </tr>
    <tr>
      <th><div align="center">Level</div></th>
      <th><div align="center">Features</div></th>
      <th><div align="center">Spells<br/>Known</div></th>
      <th><div align="center">1st<br/>Rune</div></th>
      <th><div align="center">2nd<br/>Rune</div></th>
      <th><div align="center">3rd<br/>Rune</div></th>
      <th><div align="center">Rune<br/>Die</div></th>
    </tr>
    <tr>
      <td><a href='#level-1'>1st</a></td>
      <td>
        <a href='#rune-casting'>Rune Casting</a>,
        <a href='#level-1'>Lichborne</a>
      </td>
      <td><div align="center">-</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td rowspan="3"><div align="center">1d4</div></td>
    </tr>
    <tr>
      <td><a href='#level-2'>2nd</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Fighting_Style'>Fighting Style</a>,
        <a href='#runeforging'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Runeforging.png" height="25" width="25" align="top" alt="Runeforging" />Runeforging</a>
      </td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='#level-3'>3rd</a></td>
      <td>
        <a href='#level-3'>Choose a subclass</a>
      </td>
      <td><div align="center">3</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='#level-4'>4th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a>,
        <a href='#level-4'>Subclass Feature</a>
      </td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td rowspan="3"><div align="center">1d6</div></td>
    </tr>
    <tr>
      <td><a href='#level-5'>5th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Extra_Attack'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_ExtraAttack.png" height="25" width="25" align="top" alt="Extra Attack" />Extra Attack</a>
      </td>
      <td><div align="center">5</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='#level-6'>6th</a></td>
      <td>
        <a href='#level-6'>Subclass Feature</a>
      </td>
      <td><div align="center">6</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='#level-7'>7th</a></td>
      <td>
        <a href='#rune-tap'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_RuneTap.png" height="25" width="25" align="top" alt="Rune Tap" />Rune Tap</a>
      </td>
      <td><div align="center">7</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
      <td rowspan="3"><div align="center">1d8</div></td>
    </tr>
    <tr>
      <td><a href='#level-8'>8th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a>
      </td>
      <td><div align="center">8</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='#level-9'>9th</a></td>
      <td>
        <a href='#will-of-the-necropolis'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_WillOfTheNecropolis.png" height="25" width="25" align="top" alt="Will of the Necropolis" />Will of the Necropolis</a>
      </td>
      <td><div align="center">9</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='#level-10'>10th</a></td>
      <td>
        <a href='#level-10'>Subclass Feature</a>
      </td>
      <td><div align="center">10</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
      <td rowspan="3"><div align="center">1d10</div></td>
    </tr>
    <tr>
      <td><a href='#level-11'>11th</a></td>
      <td>
        <a href='#rune-mastery'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon2.png" height="25" width="25" align="top" alt="Rune Mastery" />Rune Mastery</a>
      </td>
      <td><div align="center">11</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='#level-12'>12th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a>
      </td>
      <td><div align="center">12</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
  </tbody>
</table>

<!-- /excerpt: table -->

## Class Information

**Hit pints**

- At level 1: 10 + [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution Modifier" />CON](<https://bg3.wiki/wiki/Constitution>) Modifier
- On level up: 6 + [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution Modifier" />CON](<https://bg3.wiki/wiki/Constitution>) Modifier

**Key abilities**

- [<img src="Game/AbilityIcons/strength.png" height="25" width="25" align="top" alt="Strength" />Strength](<https://bg3.wiki/wiki/Strength>) or [<img src="Game/AbilityIcons/dexterity.png" height="25" width="25" align="top" alt="Dexterity" />Dexterity](<https://bg3.wiki/wiki/Dexterity>) for physical attacks
- [<img src="Game/AbilityIcons/intelligence.png" height="25" width="25" align="top" alt="Intelligence" />Intelligence](<https://bg3.wiki/wiki/Intelligence>) for Rune Spell DCs and Attack Rolls
- [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution" />Constitution](<https://bg3.wiki/wiki/Constitution>) for Hit Points and [<img src="Game/Tooltips/ico_concentration.png" height="25" width="25" align="top" alt="Concentration" />Concentration](<https://bg3.wiki/wiki/Concentration>) Checks

**Saving Throw Proficiencies**
- [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution" />Constitution](<https://bg3.wiki/wiki/Constitution>), [<img src="Game/AbilityIcons/intelligence.png" height="25" width="25" align="top" alt="Intelligence" />Intelligence](<https://bg3.wiki/wiki/Intelligence>)

**Equipment proficiencies**
- [<img src="Game/CharacterPanel/ico_prof_simple.png" height="25" width="25" align="top" alt="Simple Weapons" />Simple weapons](<https://bg3.wiki/wiki/Simple_weapons>), [<img src="Game/CharacterPanel/ico_prof_martial.png" height="25" width="25" align="top" alt="Martial Weapons" />Martial weapons](<https://bg3.wiki/wiki/Martial_weapons>)
- [<img src="Game/Shared_c/ProficiencyIcons/ico_proficiency_lightArmour.png" height="25" width="25" align="top" alt="Light Armour" />Light armour](<https://bg3.wiki/wiki/Armour#List_of_light_armour>), [<img src="Game/Shared_c/ProficiencyIcons/ico_proficiency_mediumArmour.png" height="25" width="25" align="top" alt="Medium Armour" />Medium armour](<https://bg3.wiki/wiki/Armour#List_of_medium_armour>), [<img src="Game/Shared_c/ProficiencyIcons/ico_proficiency_heavyArmour.png" height="25" width="25" align="top" alt="Heavy Armour" />Heavy armour](<https://bg3.wiki/wiki/Armour#List_of_heavy_armour>)

**Skills with proficiency (Choose 2)**
- [<img src="Game/Shared_c/c_SkillsIcons/Athletics.png" height="25" width="25" align="top" alt="Athletics" />Athletics](<https://bg3.wiki/wiki/Athletics>), [<img src="Game/Shared_c/c_SkillsIcons/Deception.png" height="25" width="25" align="top" alt="Deception" />Deception](<https://bg3.wiki/wiki/Deception>), [<img src="Game/Shared_c/c_SkillsIcons/Intimidation.png" height="25" width="25" align="top" alt="Intimidation" />Intimidation](<https://bg3.wiki/wiki/Intimidation>), [<img src="Game/Shared_c/c_SkillsIcons/Perception.png" height="25" width="25" align="top" alt="Perception" />Perception](<https://bg3.wiki/wiki/Perception>), [<img src="Game/Shared_c/c_SkillsIcons/SleightOfHand.png" height="25" width="25" align="top" alt="Sleight of Hand" />Sleight of Hand](<https://bg3.wiki/wiki/Sleight_Of_Hand>), [<img src="Game/Shared_c/c_SkillsIcons/Survival.png" height="25" width="25" align="top" alt="Survival" />Survival](<https://bg3.wiki/wiki/Survival>)

**Starting Equipment**
- <img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_WPN_HUM_Longsword_Adamantine_A.png" height="25" width="25" align="top" /> Runed Soulblade,
  <img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_ARM_Ketheric_Body_B.png" height="25" width="25" align="top" /> Acherus Knight's Mail,
  <img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_ARM_Boots_Metal_B.png" height="25" width="25" align="top" /> Acherus Knight's Greaves,
  <img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_ARM_Gloves_Metal_2.png" height="25" width="25" align="top" /> Acherus Knight's Gauntlets

### Rune Casting

*For a list of rune spells available to the Death Knight, see [List of Death Knight Spells](<Death-Knight-Spells>)*

**Spellcasting Ability**

- [<img src="Game/AbilityIcons/intelligence.png" height="25" width="25" align="top" alt="Intelligence" />Intelligence](<https://bg3.wiki/wiki/Intelligence>)

**Known spells**

- Death Knight Spells are Always Prepared. In exchange, Death Knights know fewer Spells at low levels.

**Rune Casting**
- Instead of spell slots, Death Knights use [<img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune](<Death-Knight#rune-casting>), [<img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune](<Death-Knight#rune-casting>), and [<img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune](<Death-Knight#rune-casting>) to cast rune "spells"[*](# "Like Way of the Four Elements 'spells', these do not have the `IsSpell` tag and are instead considered Class Actions.").
- Death Knights have a limited number of Runes, but regain them by taking a [Short Rest](<https://bg3.wiki/wiki/Short_Rest>) or [Long Rest](<https://bg3.wiki/wiki/Long_Rest>).
- Death Knights learn higher level spells than other Martial/Caster hybrids, but they can't use them as often.

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_RuneDie.png" height="40" width="40" align="left" alt="" />

#### Rune Die

Many Rune Spells will scale the die they use. Starts out as a d4, increasing to a d6 at Death Knight Level 4, then to a d8 at Death Knight Level 7, then a d10 at Death Knight Level 10.

## Level Information

### Level 1

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_RuneDie.png" height="40" width="40" align="left" alt="" />

#### Rune Die: 1d4


#### Runes: 1 [<img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune](<Death-Knight#rune-casting>), 1 [<img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune](<Death-Knight#rune-casting>), 1 [<img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune](<Death-Knight#rune-casting>)

#### Initial Rune Spells

[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathStrike.png" height="25" width="25" align="top" alt="Death Strike" />Death Strike](<Death-Knight-Spells#death-strike>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_FrostStrike.png" height="25" width="25" align="top" alt="Frost Strike" />Frost Strike](<Death-Knight-Spells#frost-strike>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathCoil.png" height="25" width="25" align="top" alt="Death Coil" />Death Coil](<Death-Knight-Spells#death-coil>)

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_Lichborne.png" height="40" width="40" align="left" alt="" />

#### Lichborne

You are considered to be Undead. You can't be **Poisoned** and are immune to many mind altering spells, but can't be healed by many traditional healing spells.

*Note: This passive is not learned when [Multiclassing](<https://bg3.wiki/wiki/Classes#Multiclassing>) into Death Knight--only if you are a Death Knight at Level 1*

### Level 2

**[Fighting Style](<https://bg3.wiki/wiki/Fighting_Style>)**
- [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_FightingStyle_Defense.png" height="25" width="25" align="top" alt="Defence" />Defence](<https://bg3.wiki/wiki/Defence>)
  - You gain a +1 bonus to [<img src="Game/Tooltips/ico_AC.png" height="25" width="25" align="top" alt="Armour Class" />Armour Class](<https://bg3.wiki/wiki/Armour_Class>) while wearing <a href='https://bg3.wiki/w/index.php?go=Go&amp;search=Armour'>Armour</a>.
- [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_FightingStyle_GreatWeaponFighting.png" height="25" width="25" align="top" alt="Great Weapon Fighting" />Great Weapon Fighting](<https://bg3.wiki/wiki/Great_Weapon_Fighting>)
  - When you roll a 1 or 2 on a damage die for an attack with a **Two-Handed** melee weapon, that die is rerolled once.
- [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_FightingStyle_TwoWeaponFighting.png" height="25" width="25" align="top" alt="Two-Weapon Fighting" />Two-Weapon Fighting](<https://bg3.wiki/wiki/Two-Weapon_Fighting>)
  - When you make an offhand attack, you can add your <a href='https://bg3.wiki/w/index.php?go=Go&amp;search=Ability+Modifier'>Ability Modifier</a> to the damage of the attack.

<img src="images/ControllerIcons/skills_png/Action_DeathKnight_Runeforging.png" height="40" width="40" align="left" alt="" />

#### Runeforging

You gain the ability to engrave runes onto your weapons to enhance them with magical effects.

Runes do not have any effect if their wielders do not have the ability to **Runeforge**.

Runes are more powerful when forged on **[<img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_WPN_HUM_Longsword_Adamantine_A.png" height="25" width="25" align="top" alt="Runeblades" />Runeblades](<#runeblades>)**.

<img src="images/ControllerIcons/skills_png/Action_DeathKnight_Razorice.png" height="40" width="40" align="left" alt="" />

##### Rune of Razorice

Engrave your weapon(s) with a rune that adds 1 [<img src="Game/Shared_c/c_damage_icons/c_ico_dmg_cold.png" height="25" width="19" align="top" alt="Cold Damage" />Cold](<https://bg3.wiki/wiki/Cold>) to attacks.

<img src="images/ControllerIcons/skills_png/Action_DeathKnight_FallenCrusader.png" height="40" width="40" align="left" alt="" />

##### Rune of the Fallen Crusader

Engrave your weapon(s) with a rune that restores 1 [<img src="Game/Shared/ico_healing.png" height="25" width="25" align="top" alt="Hit Points" />hit point](<https://bg3.wiki/wiki/Hit_points>) when you hit an enemy in combat.

<img src="images/ControllerIcons/skills_png/Action_DeathKnight_Stoneskin_Gargoyle.png" height="40" width="40" align="left" alt="" />

##### Rune of the Stoneskin Gargoyle

Engrave your weapon with a rune that gives its wielder +1 to Strength and Constituion **Saving Throws**. Works only for weapons being wielded with two hands.


<img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_WPN_HUM_Longsword_Adamantine_A.png" height="40" width="40" align="left" alt="" />

##### Runeblades

The Death Knight starter longsword "Runed Soulblade" is a special weapon classified as a **Runeblade**.

When **Runeforged**, this weapon binds to you and becomes Magical. At 4th Death Knight level, this gains up to a +1 Enchantment, increasing to +2 at 7th level and +3 at 10th level.

These enchantments also increase the power of applied Runes.

**More Runeblades may be added in the future**

#### Rune Spells Known: 2

- Choose 2 Rune Spells from the [Death Knight Spell List](<Death-Knight-Spells>).

#### New Rune Spells

[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_AntiMagicShell.png" height="25" width="25" align="top" alt="Anti-Magic Shell" />Anti-Magic Shell](<Death-Knight-Spells#anti-magic-shell>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_ArmorOfAgathys.png" height="25" width="25" align="top" alt="Armour of Arthas" />Armour of Arthas](<Death-Knight-Spells#armour-of-arthas>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Conjuration_ArmsOfHadar_2.png" height="25" width="25" align="top" alt="Abomination Limb" />Abomination Limb](<Death-Knight-Spells#abomination-limb>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathsAdvance.png" height="25" width="25" align="top" alt="Death's Advance" />Death&#39;s Advance](<Death-Knight-Spells#deaths-advance>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_FalseLife.png" height="25" width="25" align="top" alt="Gloom Ward" />Gloom Ward](<Death-Knight-Spells#gloom-ward>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_Bane_2.png" height="25" width="25" align="top" alt="Scourge" />Scourge](<Death-Knight-Spells#scourge>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_ChainsOfIce.png" height="25" width="25" align="top" alt="Chains of Ice" />Chains of Ice](<Death-Knight-Spells#chains-of-ice>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_CommandHalt.png" height="25" width="25" align="top" alt="Dark Command" />Dark Command](<Death-Knight-Spells#dark-command>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_CompelledDuel.png" height="25" width="25" align="top" alt="Evenly Matched" />Evenly Matched](<Death-Knight-Spells#evenly-matched>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathAndDecay.png" height="25" width="25" align="top" alt="Death and Decay" />Death and Decay](<Death-Knight-Spells#death-and-decay>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_MindFreeze.png" height="25" width="25" align="top" alt="Mind Freeze" />Mind Freeze](<Death-Knight-Spells#mind-freeze>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_PathOfFrost.png" height="25" width="25" align="top" alt="Path of Frost" />Path of Frost](<Death-Knight-Spells#path-of-frost>)

### Level 3

#### Rune Spells Known: 3

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### New Rune Spells

[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathGrip.png" height="25" width="25" align="top" alt="Death Grip" />Death Grip](<Death-Knight-Spells#death-grip>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_SacrificialPact.png" height="25" width="25" align="top" alt="Sacrificial Pact" />Sacrificial Pact](<Death-Knight-Spells#sacrificial-pact>)

#### Select a subclass

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <img src="images/ClassIcons/BloodDK.png" alt="Blood DK" height=150 width="150" />
          <br/>
          <a href='Death-Knight---Blood'>Blood</a>
        </div>
      </th>
      <th>
        <div align="center">
        <img src="images/ClassIcons/FrostDK.png" alt="Frost DK" height=150 width="150" />
          <br/>
          <a href='Death-Knight---Frost'>Frost</a>
        </div>
      </th>
      <th>
        <div align="center">
        <img src="images/ClassIcons/UnholyDK.png" alt="Unholy DK" height=150 width="150" />
          <br/>
          <a href='Death-Knight---Unholy'>Unholy</a>
        </div>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune</a>
          </li>
          <li>
            Known Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#blood-boil'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_BloodBoil.png" height="25" width="25" align="top" alt="Blood Boil" />Blood Boil</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#marrowrend'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Marrowrend.png" height="25" width="25" align="top" alt="Marrowrend" />Marrowrend</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#heart-strike'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_HeartStrike.png" height="25" width="25" align="top" alt="Heart Strike" />Heart Strike</a>
              </li>
            </ul>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#dancing-rune-weapon'><img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_SpiritualWeapon.png" height="25" width="25" align="top" alt="Dancing Rune Weapon" />Dancing Rune Weapon</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#subduing-grasp-person'><img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_HoldPerson.png" height="25" width="25" align="top" alt="Subduing Grasp: Person" />Subduing Grasp: Person</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune</a>
          </li>
          <li>
            Known Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#howling-blast'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_HowlingBlast.png" height="25" width="25" align="top" alt="Howling Blast" />Howling Blast</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#obliterate'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Obliterate.png" height="25" width="25" align="top" alt="Obliterate" />Obliterate</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#frostscythe'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Frostscythe.png" height="25" width="25" align="top" alt="Frostscythe" />Frostscythe</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune</a>
          </li>
          <li>
            Known Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#outbreak'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Outbreak.png" height="25" width="25" align="top" alt="Outbreak" />Outbreak</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#festering-strike'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_FesteringStrike.png" height="25" width="25" align="top" alt="Festering Strike" />Festering Strike</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#scourge-strike'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_ScourgeStrike.png" height="25" width="25" align="top" alt="Scourge Strike" />Scourge Strike</a>
              </li>
            </ul>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#enfeeble'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_RayOfInfeeblement.png" height="25" width="25" align="top" alt="Enfeeble" />Enfeeble</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 4

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>).

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_RuneDie.png" height="40" width="40" align="left" alt="" />

#### Rune Die: 1d6

#### Rune Spells Known: 4

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).


#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Blood#blood-shield'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_BloodShield.png" height="25" width="25" align="top" alt="Blood Shield" />Blood Shield</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Frost#frozen-heart'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_FrozenHeart.png" height="25" width="25" align="top" alt="Frozen Heart" />Frozen Heart</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Unholy#dreadblade'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_Dreadblade.png" height="25" width="25" align="top" alt="Dreadblade" />Dreadblade</a>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>


### Level 5

<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_ExtraAttack.png" height="40" width="40" align="left" alt="" />

### Extra Attack

- You can attack twice, instead of once, whenever you take the Attack action on your turn.

#### Rune Spells Known: 5

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#sanlayn-touch'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_VampiricTouch.png" height="25" width="25" align="top" alt="San'layn Touch" />San&#39;layn Touch</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#absolute-zero'><img src="Game/ControllerUIIcons/skills_png/Spell_Conjuration_HungerOfHadar.png" height="25" width="25" align="top" alt="Absolute Zero" />Absolute Zero</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#raise-ally'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_RaiseAlly.png" height="25" width="25" align="top" alt="Raise Ally" />Raise Ally</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#unholy-aura'><img src="images/Tooltips/Icons/Spell_Conjuration_SpiritGuardians_Necrotic.png" height="25" width="25" align="top" alt="Unholy Aura" />Unholy Aura</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#raise-dead'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_AnimateDead_Skeleton.png" height="25" width="25" align="top" alt="Raise Dead" />Raise Dead</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 6

#### Rune Spells Known: 6

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Blood#dark-succor'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathStrike.png" height="25" width="25" align="top" alt="Dark Succor" />Dark Succor</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Frost#rime'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_HowlingBlast.png" height="25" width="25" align="top" alt="Rime" />Rime</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Unholy#sudden-doom'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathCoil.png" height="25" width="25" align="top" alt="Sudden Doom" />Sudden Doom</a>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 7

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_RuneDie.png" height="40" width="40" align="left" alt="" />

#### Rune Die: 1d8

#### Rune Spells Known: 7

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### Additional Runes: +1 [<img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune](<Death-Knight#rune-casting>), +1 [<img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune](<Death-Knight#rune-casting>), +1 [<img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune](<Death-Knight#rune-casting>)

#### New Rune Spells

[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_AntiMagicZone.png" height="25" width="25" align="top" alt="Anti-Magic Zone" />Anti-Magic Zone](<Death-Knight-Spells#anti-magic-zone>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_DarkTransformation.png" height="25" width="25" align="top" alt="Dark Transformation" />Dark Transformation](<Death-Knight-Spells#dark-transformation>),
[<img src="images/ControllerIcons/skills_png/Action_DeathKnight_RaiseAlly.png" height="25" width="25" align="top" alt="Raise Ally" />Raise Ally](<Death-Knight-Spells#raise-ally>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_VampiricTouch.png" height="25" width="25" align="top" alt="San'layn Touch" />San&#39;layn Touch](<Death-Knight-Spells#sanlayn-touch>),
[<img src="Game/ControllerUIIcons/skills_png/Spell_Conjuration_HungerOfHadar.png" height="25" width="25" align="top" alt="Absolute Zero" />Absolute Zero](<Death-Knight-Spells#absolute-zero>)

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        (none)
      </td>
      <td>
        New Rune Spells:
        <ul>
          <li>
            <a href='Death-Knight-Spells#avalanche'><img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_IceStorm.png" height="25" width="25" align="top" alt="Avalanche" />Avalanche</a>
          </li>
        </ul>
      </td>
      <td>
        New Rune Spells:
        <ul>
          <li>
            <a href='Death-Knight-Spells#dark-transformation'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_DarkTransformation.png" height="25" width="25" align="top" alt="Dark Transformation" />Dark Transformation</a>
          </li>
          <li>
            <a href='Death-Knight-Spells#raise-gargoyle'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_AnimateDead.png" height="25" width="25" align="top" alt="Raise Gargoyle" />Raise Gargoyle</a>
          </li>
          <li>
            <a href='Death-Knight-Spells#defile'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_Blight.png" height="25" width="25" align="top" alt="Defile" />Defile</a>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<img src="images/ControllerIcons/skills_png/Action_DeathKnight_RuneTap.png" height="40" width="40" align="left" alt="" />

#### Rune Tap

Convert 2 of one Rune into 1 of another Rune.

### Level 8

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>).

#### Rune Spells Known: 8

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).


### Level 9

#### Rune Spells Known: 9

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#subduing-grasp-monster'><img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_HoldMonster.png" height="25" width="25" align="top" alt="Subduing Grasp: Monster" />Subduing Grasp: Monster</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#breath-of-sindragosa'><img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_ConeOfCold.png" height="25" width="25" align="top" alt="Breath of Sindragosa" />Breath of Sindragosa</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#army-of-the-dead'><img src="Game/ControllerUIIcons/skills_png/Spell_WakeTheDead.png" height="25" width="25" align="top" alt="Army of the Dead" />Army of the Dead</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_WillOfTheNecropolis.png" height="40" width="40" align="left" alt="" />

#### Will of the Necropolis

You have **Advantage** on **Concentration** and Death **Saving Throws**.

### Level 10

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_RuneDie.png" height="40" width="40" align="left" alt="" />

#### Rune Die: 1d10

#### Rune Spells Known: 10

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Blood#crimson-scourge'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathAndDecay.png" height="25" width="25" align="top" alt="Crimson Scourge" />Crimson Scourge</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Frost#killing-machine'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_KillingMachine.png" height="25" width="25" align="top" alt="Killing Machine" />Killing Machine</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Unholy#improved-death-coil'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_DeathCoil.png" height="25" width="25" align="top" alt="Improved Death Coil" />Improved Death Coil</a>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 11

#### Rune Spells Known: 11

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).

<img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon2.png" height="40" width="40" align="left" alt="" />

#### Rune Mastery

Each subclass chooses one of it options for a new passive feature.

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Blood#empower-rune-weapon'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon_Blood.png" height="25" width="25" align="top" alt="Empower Rune Weapon" />Empower Rune Weapon</a>
          </li>
          <li>
            <a href='Death-Knight---Blood#carnage'><img src="images/ControllerIcons/skills_png/Status_DeathKnight_BoneShield.png" height="25" width="25" align="top" alt="Carnage" />Carnage</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Frost#empower-rune-weapon'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon_Frost.png" height="25" width="25" align="top" alt="Empower Rune Weapon" />Empower Rune Weapon</a>
          </li>
          <li>
            <a href='Death-Knight---Frost#obliteration'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Obliterate.png" height="25" width="25" align="top" alt="Obliteration" />Obliteration</a>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            <a href='Death-Knight---Unholy#empower-rune-weapon'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon_Unholy.png" height="25" width="25" align="top" alt="Empower Rune Weapon" />Empower Rune Weapon</a>
          </li>
          <li>
            <a href='Death-Knight---Unholy#superstrain'><img src="images/ControllerIcons/skills_png/Status_DeathKnight_VirulentPlague.png" height="25" width="25" align="top" alt="Superstrain" />Superstrain</a>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>


#### Subclass feature

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <a href='Death-Knight---Blood'>Blood</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Frost'>Frost</a>
        </p>
      </th>
      <th>
        <div align="center">
          <a href='Death-Knight---Unholy'>Unholy</a>
        </p>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/BloodRune.png" height="25" width="25" align="top" alt="Blood Rune" />Blood Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#bloodshot'><img src="Game/ControllerUIIcons/skills_png/Spell_Eyebite_Panicked.png" height="25" width="25" align="top" alt="Bloodshot" />Bloodshot</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/FrostRune.png" height="25" width="25" align="top" alt="Frost Rune" />Frost Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#glacial-advance'><img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_WallOfIce.png" height="25" width="25" align="top" alt="Glacial Advance" />Glacial Advance</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
      <td>
        <ul>
          <li>
            +1 <a href='Death-Knight#rune-casting'><img src="images/ActionResources_c/Icons/Resources/UnholyRune.png" height="25" width="25" align="top" alt="Unholy Rune" />Unholy Rune</a>
          </li>
          <li>
            New Rune Spells:
            <ul>
              <li>
                <a href='Death-Knight-Spells#apocalypse'><img src="Game/ControllerUIIcons/skills_png/Spell_CircleOfDeath.png" height="25" width="25" align="top" alt="Apocalypse" />Apocalypse</a>
              </li>
              <li>
                <a href='Death-Knight-Spells#commander-of-the-dead'><img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_CreateUndead.png" height="25" width="25" align="top" alt="Commander of the Dead" />Commander of the Dead</a>
              </li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 12

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>).

#### Rune Spells Known: 12

- Choose 1 additional Rune Spell from the [Death Knight Spell List](<Death-Knight-Spells>).
- Optionally, choose 1 known Rune Spell and replace it with another in the [Death Knight Spell List](<Death-Knight-Spells>).
