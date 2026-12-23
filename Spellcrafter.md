# Spellcrafter

<!-- markdownlint-configure-file {"MD013": false, "MD033": false, "MD024": {"siblings_only": true}, "MD036": false, "MD055": false, "MD056": false} -->

**Spellcrafter** is a new class added by the Spellcrafting mod. Instead of getting [<img src="Game/Tooltips/ico_spellSlotTT.png" height="25" width="25" align="top" alt="Spell Slot" />Spell Slots](<https://bg3.wiki/wiki/Spell_slot>) and learning normal spells, Spellcrafters get a pool of [<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="25" width="25" align="top" alt="Mana" />Mana](<Spellcrafter#mana>) to spend on customized spells that they assemble at the moment of casting. Crafted spells have 3 main components: a [Spellcraft Base](<Spellcraft-Bases>) that sets its damage type and/or saving throw, a [Spellcraft Delivery](<Spellcraft-Deliveries>) that sets its range / targets / area / etc., and optionally a [Spellcraft Effect](<Spellcraft-Effects>) to apply a status condition. Spellcrafters use Intelligence for their casting.

**Hotbar tip:** Press K and drag your Spellcraft toggles in the Common tab onto the main hotbar. Use the + button to make room, and the Lock icon to unlock for easier movement.

<img align="right" alt="Spellcrafter Class Icon" height="150" width="150" src="images/ClassIcons/Spellcrafter.png" />


<h3>

> "You manipulate the Weave itself to craft and cast spells of your own design."

</h3>

The Spellcrafter subclasses are:

<span>
<h3>
<a href='Spellcrafter---Spellslinger'>Spellslinger</a>
&nbsp;⋅
<a href='Spellcrafter---Spellblade'>Spellblade</a>
&nbsp;⋅
<a href='Spellcrafter---Spellwarden'>Spellwarden</a>
</h3>
</span>

<table>
  <tbody>
    <tr>
      <th colspan="7"><div align="center">Spellcrafter Class Progression</div></th>
    </tr>
    <tr>
      <th><div align="center">Level</div></th>
      <th><div align="center">Features</div></th>
      <th><div align="center">Bases<br/>Known</div></th>
      <th><div align="center">Deliveries<br/>Known</div></th>
      <th><div align="center">Effects<br/>Known</div></th>
      <th><div align="center">Mana</div></th>
      <th><div align="center">Max Mana<br/>per Spell</div></th>
    </tr>
    <tr>
      <td><a href='#level-1'>1</a></td>
      <td><a href='#spellcrafting'>Spellcrafting</a>, <a href='#spellcraft-power-i'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_1.png" height="25" width="25" align="top" alt="Spellcraft Power I" />Spellcraft Power I</a>, <a href='#spellcraft-focus'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="25" width="25" align="top" alt="Spellcraft Focus" />Spellcraft Focus</a>, <a href='#level-1'>Choose a subclass</a></td>
      <td><div align="center">3</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='#level-2'>2</a></td>
      <td>-</td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">10</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='#level-3'>3</a></td>
      <td><a href='#spellcraft-power-ii'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_2.png" height="25" width="25" align="top" alt="Spellcraft Power II" />Spellcraft Power II</a></td>
      <td><div align="center">5</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">15</div></td>
      <td><div align="center">3</div></td>
    </tr>
    <tr>
      <td><a href='#level-4'>4</a></td>
      <td><a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a></td>
      <td><div align="center">6</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">20</div></td>
      <td><div align="center">4</div></td>
    </tr>
    <tr>
      <td><a href='#level-5'>5</a></td>
      <td><a href='#spellcraft-power-iii'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_3.png" height="25" width="25" align="top" alt="Spellcraft Power III" />Spellcraft Power III</a>, <a href='#proficient-spellcrafting'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Proficient Spellcrafting" />Proficient Spellcrafting</a>, <a href='#level-5'>Subclass Feature</a></td>
      <td><div align="center">7</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">25</div></td>
      <td><div align="center">5</div></td>
    </tr>
    <tr>
      <td><a href='#level-6'>6</a></td>
      <td>-</td>
      <td><div align="center">8</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">7</div></td>
      <td><div align="center">30</div></td>
      <td><div align="center">6</div></td>
    </tr>
    <tr>
      <td><a href='#level-7'>7</a></td>
      <td><a href='#spellcraft-power-iv'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_4.png" height="25" width="25" align="top" alt="Spellcraft Power IV" />Spellcraft Power IV</a></td>
      <td><div align="center">9</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">8</div></td>
      <td><div align="center">35</div></td>
      <td><div align="center">7</div></td>
    </tr>
    <tr>
      <td><a href='#level-8'>8</a></td>
      <td><a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a></td>
      <td><div align="center">10</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">9</div></td>
      <td><div align="center">40</div></td>
      <td><div align="center">8</div></td>
    </tr>
    <tr>
      <td><a href='#level-9'>9</a></td>
      <td><a href='#spellcraft-power-v'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_5.png" height="25" width="25" align="top" alt="Spellcraft Power V" />Spellcraft Power V</a></td>
      <td><div align="center">11</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">10</div></td>
      <td><div align="center">45</div></td>
      <td><div align="center">9</div></td>
    </tr>
    <tr>
      <td><a href='#level-10'>10</a></td>
      <td><a href='#expert-spellcrafting'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Expert Spellcrafting" />Expert Spellcrafting</a>, <a href='#level-10'>Subclass Feature</a></td>
      <td><div align="center">12</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">11</div></td>
      <td><div align="center">50</div></td>
      <td><div align="center">10</div></td>
    </tr>
    <tr>
      <td><a href='#level-11'>11</a></td>
      <td><a href='#spellcraft-power-vi'><img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_6.png" height="25" width="25" align="top" alt="Spellcraft Power VI" />Spellcraft Power VI</a></td>
      <td><div align="center">13</div></td>
      <td><div align="center">7</div></td>
      <td><div align="center">12</div></td>
      <td><div align="center">55</div></td>
      <td><div align="center">11</div></td>
    </tr>
    <tr>
      <td><a href='#level-12'>12</a></td>
      <td><a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a></td>
      <td><div align="center">14</div></td>
      <td><div align="center">7</div></td>
      <td><div align="center">13</div></td>
      <td><div align="center">60</div></td>
      <td><div align="center">12</div></td>
    </tr>
  </tbody>
</table>

**Note**: Bases Known doesn't count bases that can be given automatically at level 1, such as [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Willing.png" height="25" width="25" align="top" alt="Spellcraft Base: Willing" />Spellcraft Base: Willing](<Spellcraft-Bases#spellcraft-base-willing>) or [<img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_CureWounds.png" height="25" width="25" align="top" alt="Spellcraft Base: Healing" />Spellcraft Base: Healing](<Spellcraft-Bases#spellcraft-base-healing>).

## Class Information

**Hit points**

- At level 1: 6 + [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution Modifier" />CON](<https://bg3.wiki/wiki/Constitution>) Modifier
- On level up: 4 + [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution Modifier" />CON](<https://bg3.wiki/wiki/Constitution>) Modifier

**Key abilities**

- [<img src="Game/AbilityIcons/intelligence.png" height="25" width="25" align="top" alt="Intelligence" />Intelligence](<https://bg3.wiki/wiki/Intelligence>) for Spell Save DCs and Spell Attack Rolls
- [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution" />Constitution](<https://bg3.wiki/wiki/Constitution>) for Hit Points and keeping [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="25" width="25" align="top" alt="Spellcraft Focus" />Spellcraft Focus](<#spellcraft-focus>)

**Saving Throw Proficiencies**

- [<img src="Game/AbilityIcons/intelligence.png" height="25" width="25" align="top" alt="Intelligence" />Intelligence](<https://bg3.wiki/wiki/Intelligence>), [<img src="Game/AbilityIcons/constitution.png" height="25" width="25" align="top" alt="Constitution" />Constitution](<https://bg3.wiki/wiki/Constitution>)

**Equipment proficiencies**

- [<img src="Game/CharacterPanel/ico_prof_simple.png" height="25" width="25" align="top" alt="Simple Weapons" />Simple weapons](<https://bg3.wiki/wiki/Simple_weapons>)
- No armour or shield proficiencies

**Skills with proficiency (Choose 2)**

- [<img src="Game/Shared_c/c_SkillsIcons/Arcana.png" height="25" width="25" align="top" alt="Arcana" />Arcana](<https://bg3.wiki/wiki/Arcana>), [<img src="Game/Shared_c/c_SkillsIcons/History.png" height="25" width="25" align="top" alt="History" />History](<https://bg3.wiki/wiki/History>), [<img src="Game/Shared_c/c_SkillsIcons/Insight.png" height="25" width="25" align="top" alt="Insight" />Insight](<https://bg3.wiki/wiki/Insight>), [<img src="Game/Shared_c/c_SkillsIcons/Investigation.png" height="25" width="25" align="top" alt="Investigation" />Investigation](<https://bg3.wiki/wiki/Investigation>), [<img src="Game/Shared_c/c_SkillsIcons/Medicine.png" height="25" width="25" align="top" alt="Medicine" />Medicine](<https://bg3.wiki/wiki/Medicine>), [<img src="Game/Shared_c/c_SkillsIcons/Religion.png" height="25" width="25" align="top" alt="Religion" />Religion](<https://bg3.wiki/wiki/Religion>)

**Starting Equipment**

- The same as a <a href='https://bg3.wiki/w/index.php?go=Go&amp;search=Wizard'>Wizard</a>, including a Quarterstaff, a Robe, Shoes and 2 Potions of Healing.

*When [Multiclassing](<https://bg3.wiki/wiki/Classes#Multiclassing>) into Spellcrafter, the base class grants no proficiencies. You gain the equipment proficiencies listed for your chosen subclass.*

### Spellcrafting

Spellcrafters learn Spellcraft components and assemble individual spells when casting. Most components are passive toggles.

- **[Spellcraft Bases](<Spellcraft-Bases>)** are passive toggles for choosing whether your spells deal a type of damage, heal, or deal no damage, and which ability targets use if they make a saving throw.
- **[Spellcraft Effects](<Spellcraft-Effects>)** are passive toggles that add a condition or buff. Harmful effects land on enemies that fail your chosen harmful base's saving throw. Beneficial effects apply to allies when you use a non-damaging base.
- **[Spellcraft Deliveries](<Spellcraft-Deliveries>)** are the spells you cast from your hotbar. They determine how your spell reaches its targets, such as through a projectile, a melee attack, or an area of effect. Additional targets and larger areas cost more Mana.
- **[<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration.png" height="25" width="25" align="top" alt="Spellcraft Power" />Spellcraft Power](<#spellcraft-power>)** toggles spend extra Mana to increase damage or healing, or to apply a stronger version of an effect.
- **[<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="25" width="25" align="top" alt="Spellcraft Focus" />Spellcraft Focus](<#spellcraft-focus>)** is a passive toggle that makes your spell effects last much longer for 1 extra Mana. You can maintain only one focused effect at a time through a status similar to Concentration.

Your crafted spells cost the delivery's Mana plus the extra Mana for every toggle that's on. Crafted spells that deal damage or restore Hit Points cost 1 extra [<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="25" width="25" align="top" alt="Mana" />Mana](<Spellcrafter#mana>) when they also apply a Spellcraft Effect.

<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="40" width="40" align="left" alt="" />

#### Mana

Magical energy spent by your crafted spells. You gain 5 Mana per Spellcrafter level, and regain all of it on a [Long Rest](<https://bg3.wiki/wiki/Long_Rest>).

<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="40" width="40" align="left" alt="" />

#### Max Mana per Spell

The most Mana you can spend on a single spell. It's 1 per Spellcrafter level.

#### Damage

Most deliveries deal 1d8 of their base's damage, increasing with your Spellcrafter level (not character level) to 2d8 at level 5 and to 3d8 at level 10. [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Strike" />Spellcraft Delivery: Strike](<Spellcraft-Deliveries#spellcraft-delivery-strike>) and [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Shoot_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Shoot" />Spellcraft Delivery: Shoot](<Spellcraft-Deliveries#spellcraft-delivery-shoot>) instead add a flat 1d8 to their weapon damage.

<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="40" width="40" align="left" alt="" />

##### Proficient Spellcrafting

The base power of your damaging Spellcraft Bases increases from 1d8 to 2d8. This doesn't apply when casting with [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Strike" />Spellcraft Delivery: Strike](<Spellcraft-Deliveries#spellcraft-delivery-strike>) or [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Shoot_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Shoot" />Spellcraft Delivery: Shoot](<Spellcraft-Deliveries#spellcraft-delivery-shoot>).

<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="40" width="40" align="left" alt="" />

##### Expert Spellcrafting

The base power of your damaging Spellcraft Bases increases from 2d8 to 3d8. This doesn't apply when casting with [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Strike" />Spellcraft Delivery: Strike](<Spellcraft-Deliveries#spellcraft-delivery-strike>) or [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Shoot_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Shoot" />Spellcraft Delivery: Shoot](<Spellcraft-Deliveries#spellcraft-delivery-shoot>).

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power

Each Spellcraft Power tier is a separate toggle that adds damage or healing dice to your crafted spells for extra Mana. Only one tier can be on at a time. With [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Willing.png" height="25" width="25" align="top" alt="Spellcraft Base: Willing" />Spellcraft Base: Willing](<Spellcraft-Bases#spellcraft-base-willing>), Power instead upcasts effects such as [<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_FalseLife.png" height="25" width="25" align="top" alt="Spellcraft Effect: False Life" />False Life](<Spellcraft-Effects#spellcraft-effect-false-life>).

| Tier | Gained at Level | Extra Mana | Extra Damage or Healing |
| ---- | --------------- | ---------- | ----------------------- |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_1.png" height="25" width="25" align="top" alt="Spellcraft Power I" />I](<#spellcraft-power-i>) | 1 | 1 | 1d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_2.png" height="25" width="25" align="top" alt="Spellcraft Power II" />II](<#spellcraft-power-ii>) | 3 | 2 | 2d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_3.png" height="25" width="25" align="top" alt="Spellcraft Power III" />III](<#spellcraft-power-iii>) | 5 | 3 | 3d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_4.png" height="25" width="25" align="top" alt="Spellcraft Power IV" />IV](<#spellcraft-power-iv>) | 7 | 4 | 4d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_5.png" height="25" width="25" align="top" alt="Spellcraft Power V" />V](<#spellcraft-power-v>) | 9 | 5 | 5d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_6.png" height="25" width="25" align="top" alt="Spellcraft Power VI" />VI](<#spellcraft-power-vi>) | 11 | 6 | 6d8 |

<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Focus

For 1 more [<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="25" width="25" align="top" alt="Mana" />Mana](<Spellcrafter#mana>) per spell, your Spellcraft effects last much longer (usually 10 turns) as long as you keep Focusing on them, which behaves like [<img src="Game/Tooltips/ico_concentration.png" height="25" width="25" align="top" alt="Concentration" />Concentration](<https://bg3.wiki/wiki/Concentration>). When you lose Focus, the effect ends by the end of your next turn. You can end it immediately with [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_MageSlayer_BreakConcentration.png" height="25" width="25" align="top" alt="End Focus" />End Focus](<#end-focus>).

<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_MageSlayer_BreakConcentration.png" height="40" width="40" align="left" alt="" />

##### End Focus

Stop Focusing, immediately ending the Spellcraft effect you were Focusing on.

## Level Information

### Level 1

#### Mana: 5, Max Mana per Spell: 1

#### Spellcraft Bases

- Learn [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Willing.png" height="25" width="25" align="top" alt="Spellcraft Base: Willing" />Spellcraft Base: Willing](<Spellcraft-Bases#spellcraft-base-willing>).
- Choose 3 [Spellcraft Bases](<Spellcraft-Bases>) to learn.

#### Spellcraft Deliveries

- Learn [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Self_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Self" />Spellcraft Delivery: Self](<Spellcraft-Deliveries#spellcraft-delivery-self>) and [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Remote" />Spellcraft Delivery: Remote](<Spellcraft-Deliveries#spellcraft-delivery-remote>).

#### Spellcraft Effects

- Choose 2 [Spellcraft Effects](<Spellcraft-Effects>) to learn.

#### Toggles

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_1.png" height="40" width="40" align="left" alt="" />

##### Spellcraft Power I

- Gain the [Spellcraft Power I](#spellcraft-power) and [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="25" width="25" align="top" alt="Spellcraft Focus" />Spellcraft Focus](<#spellcraft-focus>) toggles.

#### Select a subclass

<table>
  <tbody>
    <tr>
      <th>
        <div align="center">
          <img src="images/ClassIcons/Spellslinger.png" alt="Spellslinger" height=150 width="150" />
          <br/>
          <a href='Spellcrafter---Spellslinger'>Spellslinger</a>
        </div>
      </th>
      <th>
        <div align="center">
          <img src="images/ClassIcons/Spellblade.png" alt="Spellblade" height=150 width="150" />
          <br/>
          <a href='Spellcrafter---Spellblade'>Spellblade</a>
        </div>
      </th>
      <th>
        <div align="center">
          <img src="images/ClassIcons/Spellwarden.png" alt="Spellwarden" height=150 width="150" />
          <br/>
          <a href='Spellcrafter---Spellwarden'>Spellwarden</a>
        </div>
      </th>
    </tr>
    <tr>
      <td>
        <ul>
          <li><a href='Spellcraft-Deliveries#spellcraft-delivery-bolt-and-beam'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Bolt_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Bolt and Beam" />Spellcraft Delivery: Bolt and Beam</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='https://bg3.wiki/wiki/Armour#List_of_light_armour'><img src="Game/Shared_c/ProficiencyIcons/ico_proficiency_lightArmour.png" height="25" width="25" align="top" alt="Light Armour" />Light armour</a> and <a href='https://bg3.wiki/wiki/Martial_weapons'><img src="Game/CharacterPanel/ico_prof_martial.png" height="25" width="25" align="top" alt="Martial Weapons" />Martial weapons</a> proficiency</li>
          <li><a href='Spellcraft-Deliveries#spellcraft-delivery-strike'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Strike" />Spellcraft Delivery: Strike</a></li>
          <li><a href='Spellcraft-Deliveries#spellcraft-delivery-shoot'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Shoot_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Shoot" />Spellcraft Delivery: Shoot</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='https://bg3.wiki/wiki/Armour#List_of_medium_armour'><img src="Game/Shared_c/ProficiencyIcons/ico_proficiency_mediumArmour.png" height="25" width="25" align="top" alt="Medium Armour" />Medium armour</a>, <a href='https://bg3.wiki/w/index.php?go=Go&amp;search=Shields'>Shields</a> and <a href='https://bg3.wiki/wiki/Simple_weapons'><img src="Game/CharacterPanel/ico_prof_simple.png" height="25" width="25" align="top" alt="Simple Weapons" />Simple weapons</a> proficiency</li>
          <li><a href='Spellcraft-Bases#spellcraft-base-healing'><img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_CureWounds.png" height="25" width="25" align="top" alt="Spellcraft Base: Healing" />Spellcraft Base: Healing</a></li>
          <li><a href='Spellcrafter---Spellwarden#warding-spellcraft'><img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_WardingBond.png" height="25" width="25" align="top" alt="Warding Spellcraft" />Warding Spellcraft</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 2

#### Mana: 10, Max Mana per Spell: 2

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_ShieldOfFaith.png" height="25" width="25" align="top" alt="Spellcraft Effect: Shield of Faith" />Shield of Faith](<Spellcraft-Effects#spellcraft-effect-shield-of-faith>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_Sanctuary.png" height="25" width="25" align="top" alt="Spellcraft Effect: Sanctuary" />Sanctuary](<Spellcraft-Effects#spellcraft-effect-sanctuary>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_ProtectionFromEvilAndGood.png" height="25" width="25" align="top" alt="Spellcraft Effect: Protection from Evil and Good" />Protection from Evil and Good](<Spellcraft-Effects#spellcraft-effect-protection-from-evil-and-good>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_CompelledDuel.png" height="25" width="25" align="top" alt="Spellcraft Effect: Compelled Duel" />Compelled Duel](<Spellcraft-Effects#spellcraft-effect-compelled-duel>)

### Level 3

#### Mana: 15, Max Mana per Spell: 3

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Deliveries

- Choose 1 additional [Spellcraft Delivery](<Spellcraft-Deliveries>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Conjuration_Web.png" height="25" width="25" align="top" alt="Spellcraft Effect: Enwebbed" />Enwebbed](<Spellcraft-Effects#spellcraft-effect-enwebbed>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_Silence.png" height="25" width="25" align="top" alt="Spellcraft Effect: Silenced" />Silenced](<Spellcraft-Effects#spellcraft-effect-silenced>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_CalmEmotions.png" height="25" width="25" align="top" alt="Spellcraft Effect: Calmed" />Calmed](<Spellcraft-Effects#spellcraft-effect-calmed>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_Blindness.png" height="25" width="25" align="top" alt="Spellcraft Effect: Blindness" />Blindness](<Spellcraft-Effects#spellcraft-effect-blindness>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_Tasha'sHideousLaughter.png" height="25" width="25" align="top" alt="Spellcraft Effect: Hideous Laughter" />Hideous Laughter](<Spellcraft-Effects#spellcraft-effect-hideous-laughter>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_Heroism.png" height="25" width="25" align="top" alt="Spellcraft Effect: Heroism" />Heroism](<Spellcraft-Effects#spellcraft-effect-heroism>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_Blur.png" height="25" width="25" align="top" alt="Spellcraft Effect: Blurred" />Blurred](<Spellcraft-Effects#spellcraft-effect-blurred>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Enlarge.png" height="25" width="25" align="top" alt="Spellcraft Effect: Enlarged" />Enlarged](<Spellcraft-Effects#spellcraft-effect-enlarged>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Reduce.png" height="25" width="25" align="top" alt="Spellcraft Effect: Reduced" />Reduced](<Spellcraft-Effects#spellcraft-effect-reduced>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_CrownOfMadness.png" height="25" width="25" align="top" alt="Spellcraft Effect: Crown of Madness" />Crown of Madness](<Spellcraft-Effects#spellcraft-effect-crown-of-madness>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_HoldPerson.png" height="25" width="25" align="top" alt="Spellcraft Effect: Hold Person" />Hold Person](<Spellcraft-Effects#spellcraft-effect-hold-person>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Evocation_MelfsAcidArrow.png" height="25" width="25" align="top" alt="Spellcraft Effect: Melf's Acid Arrow" />Melf&#39;s Acid Arrow](<Spellcraft-Effects#spellcraft-effect-melfs-acid-arrow>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_RayOfInfeeblement.png" height="25" width="25" align="top" alt="Spellcraft Effect: Feeble" />Feeble](<Spellcraft-Effects#spellcraft-effect-feeble>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Necromancy_FalseLife.png" height="25" width="25" align="top" alt="Spellcraft Effect: False Life" />False Life](<Spellcraft-Effects#spellcraft-effect-false-life>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_ProtectionFromPoison.png" height="25" width="25" align="top" alt="Spellcraft Effect: Protection from Poison" />Protection from Poison](<Spellcraft-Effects#spellcraft-effect-protection-from-poison>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_ArmorOfAgathys.png" height="25" width="25" align="top" alt="Spellcraft Effect: Armour of Agathys" />Armour of Agathys](<Spellcraft-Effects#spellcraft-effect-armour-of-agathys>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_Aid.png" height="25" width="25" align="top" alt="Spellcraft Effect: Aid" />Aid](<Spellcraft-Effects#spellcraft-effect-aid>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Barkskin.png" height="25" width="25" align="top" alt="Spellcraft Effect: Barkskin" />Barkskin](<Spellcraft-Effects#spellcraft-effect-barkskin>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_Invisibility.png" height="25" width="25" align="top" alt="Spellcraft Effect: Invisible" />Invisible](<Spellcraft-Effects#spellcraft-effect-invisible>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_MirrorImage.png" height="25" width="25" align="top" alt="Spellcraft Effect: Mirror Image" />Mirror Image](<Spellcraft-Effects#spellcraft-effect-mirror-image>)

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_2.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power II

- Gain the [Spellcraft Power II](#spellcraft-power) toggle, adding 2d8 damage or healing for 2 extra Mana.

### Level 4

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>)

#### Mana: 20, Max Mana per Spell: 4

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.

### Level 5

#### Mana: 25, Max Mana per Spell: 5

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.
- Newly available: [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Wisdom.png" height="25" width="25" align="top" alt="Spellcraft Base: Wisdom Save" />Wisdom](<Spellcraft-Bases#spellcraft-base-wisdom-save>)

#### Spellcraft Deliveries

- Choose 1 additional [Spellcraft Delivery](<Spellcraft-Deliveries>) to learn.
- Newly available: [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Glyph_Utility.png" height="25" width="25" align="top" alt="Spellcraft Delivery: Glyph" />Glyph](<Spellcraft-Deliveries#spellcraft-delivery-glyph>)

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Slow.png" height="25" width="25" align="top" alt="Spellcraft Effect: Slowed" />Slowed](<Spellcraft-Effects#spellcraft-effect-slowed>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_BeaconOfHope.png" height="25" width="25" align="top" alt="Spellcraft Effect: Beacon of Hope" />Beacon of Hope](<Spellcraft-Effects#spellcraft-effect-beacon-of-hope>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_Fear.png" height="25" width="25" align="top" alt="Spellcraft Effect: Fearful" />Fearful](<Spellcraft-Effects#spellcraft-effect-fearful>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Fly.png" height="25" width="25" align="top" alt="Spellcraft Effect: Flight" />Flight](<Spellcraft-Effects#spellcraft-effect-flight>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Haste.png" height="25" width="25" align="top" alt="Spellcraft Effect: Hastened" />Hastened](<Spellcraft-Effects#spellcraft-effect-hastened>)

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_3.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power III

- Gain the [Spellcraft Power III](#spellcraft-power) toggle, adding 3d8 damage or healing for 3 extra Mana.

#### Damage: 2d8

- Gain [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Proficient Spellcrafting" />Proficient Spellcrafting](<#proficient-spellcrafting>), increasing your crafted spells' damage to 2d8.

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th><div align="center"><a href='Spellcrafter---Spellslinger'>Spellslinger</a></div></th>
      <th><div align="center"><a href='Spellcrafter---Spellblade'>Spellblade</a></div></th>
      <th><div align="center"><a href='Spellcrafter---Spellwarden'>Spellwarden</a></div></th>
    </tr>
    <tr>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellslinger#counterspell'><img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_Counterspell.png" height="25" width="25" align="top" alt="Counterspell" />Counterspell</a></li>
          <li><a href='Spellcrafter---Spellslinger#improved-delivery-bolt-and-beam'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Bolt_Utility.png" height="25" width="25" align="top" alt="Improved Delivery: Bolt and Beam" />Improved Delivery: Bolt and Beam</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellblade#extra-attack'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_ExtraAttack.png" height="25" width="25" align="top" alt="Extra Attack" />Extra Attack</a></li>
          <li><a href='Spellcrafter---Spellblade#improved-delivery-strike-and-shoot'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Improved Delivery: Strike and Shoot" />Improved Delivery: Strike and Shoot</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellwarden#spell-ward'><img src="Game/ControllerUIIcons/skills_png/Spell_Shield.png" height="25" width="25" align="top" alt="Spell Ward" />Spell Ward</a></li>
          <li><a href='Spellcrafter---Spellwarden#improved-delivery-remote'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Improved Delivery: Remote" />Improved Delivery: Remote</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 6

#### Mana: 30, Max Mana per Spell: 6

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.

### Level 7

#### Mana: 35, Max Mana per Spell: 7

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.
- Newly available: [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Intelligence.png" height="25" width="25" align="top" alt="Spellcraft Base: Intelligence Save" />Intelligence](<Spellcraft-Bases#spellcraft-base-intelligence-save>)

#### Spellcraft Deliveries

- Choose 1 additional [Spellcraft Delivery](<Spellcraft-Deliveries>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_Confusion.png" height="25" width="25" align="top" alt="Spellcraft Effect: Confused" />Confused](<Spellcraft-Effects#spellcraft-effect-confused>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_FreedomOfMovement.png" height="25" width="25" align="top" alt="Spellcraft Effect: Freedom of Movement" />Freedom of Movement](<Spellcraft-Effects#spellcraft-effect-freedom-of-movement>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Illusion_GreaterInvisibility.png" height="25" width="25" align="top" alt="Spellcraft Effect: Greater Invisibility" />Greater Invisibility](<Spellcraft-Effects#spellcraft-effect-greater-invisibility>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Abjuration_DeathWard.png" height="25" width="25" align="top" alt="Spellcraft Effect: Death Ward" />Death Ward](<Spellcraft-Effects#spellcraft-effect-death-ward>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Transmutation_Polymorph.png" height="25" width="25" align="top" alt="Spellcraft Effect: Polymorphed" />Polymorphed](<Spellcraft-Effects#spellcraft-effect-polymorphed>)

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_4.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power IV

- Gain the [Spellcraft Power IV](#spellcraft-power) toggle, adding 4d8 damage or healing for 4 extra Mana.

### Level 8

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>)

#### Mana: 40, Max Mana per Spell: 8

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.

### Level 9

#### Mana: 45, Max Mana per Spell: 9

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.
- Newly available: [<img src="images/ControllerIcons/skills_png/Passive_Spellcrafter_Charisma.png" height="25" width="25" align="top" alt="Spellcraft Base: Charisma Save" />Charisma](<Spellcraft-Bases#spellcraft-base-charisma-save>)

#### Spellcraft Deliveries

- Choose 1 additional [Spellcraft Delivery](<Spellcraft-Deliveries>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_HoldMonster.png" height="25" width="25" align="top" alt="Spellcraft Effect: Hold Monster" />Hold Monster](<Spellcraft-Effects#spellcraft-effect-hold-monster>), [<img src="Game/ControllerUIIcons/skills_png/Spell_Enchantment_DominatePerson.png" height="25" width="25" align="top" alt="Spellcraft Effect: Dominated" />Dominated](<Spellcraft-Effects#spellcraft-effect-dominated>)

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_5.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power V

- Gain the [Spellcraft Power V](#spellcraft-power) toggle, adding 5d8 damage or healing for 5 extra Mana.

### Level 10

#### Mana: 50, Max Mana per Spell: 10

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.

#### Damage: 3d8

- Gain [<img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Expert Spellcrafting" />Expert Spellcrafting](<#expert-spellcrafting>), increasing your crafted spells' damage to 3d8.

#### Subclass feature

<table>
  <tbody>
    <tr>
      <th><div align="center"><a href='Spellcrafter---Spellslinger'>Spellslinger</a></div></th>
      <th><div align="center"><a href='Spellcrafter---Spellblade'>Spellblade</a></div></th>
      <th><div align="center"><a href='Spellcrafter---Spellwarden'>Spellwarden</a></div></th>
    </tr>
    <tr>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellslinger#superior-delivery-bolt-and-beam'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Bolt_Utility.png" height="25" width="25" align="top" alt="Superior Delivery: Bolt and Beam" />Superior Delivery: Bolt and Beam</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellblade#superior-delivery-strike-and-shoot'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Strike_Utility.png" height="25" width="25" align="top" alt="Superior Delivery: Strike and Shoot" />Superior Delivery: Strike and Shoot</a></li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href='Spellcrafter---Spellwarden#superior-delivery-remote'><img src="images/ControllerIcons/skills_png/Action_Spellcrafter_Remote_Utility.png" height="25" width="25" align="top" alt="Superior Delivery: Remote" />Superior Delivery: Remote</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Level 11

#### Mana: 55, Max Mana per Spell: 11

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Deliveries

- Choose 1 additional [Spellcraft Delivery](<Spellcraft-Deliveries>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
- Newly available: [<img src="Game/ControllerUIIcons/skills_png/Spell_Conjuration_HeroesFeast.png" height="25" width="25" align="top" alt="Spellcraft Effect: Thoroughly Stuffed" />Thoroughly Stuffed](<Spellcraft-Effects#spellcraft-effect-thoroughly-stuffed>)

<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_6.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Power VI

- Gain the [Spellcraft Power VI](#spellcraft-power) toggle, adding 6d8 damage or healing for 6 extra Mana.

### Level 12

#### Choose a [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat](<https://bg3.wiki/wiki/Feat>)

#### Mana: 60, Max Mana per Spell: 12

#### Spellcraft Bases

- Choose 1 additional [Spellcraft Base](<Spellcraft-Bases>) to learn.

#### Spellcraft Effects

- Choose 1 additional [Spellcraft Effect](<Spellcraft-Effects>) to learn.
