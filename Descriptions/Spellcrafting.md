# **[View the Full Wiki Here](<Spellcrafter>)**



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

## Spellcrafting

Spellcrafters learn Spellcraft components and assemble individual spells when casting. Most components are passive toggles.

- **[Spellcraft Bases](<Spellcraft-Bases>)** are passive toggles for choosing whether your spells deal a type of damage, heal, or deal no damage, and which ability targets use if they make a saving throw.
- **[Spellcraft Effects](<Spellcraft-Effects>)** are passive toggles that add a condition or buff. Harmful effects land on enemies that fail your chosen harmful base's saving throw. Beneficial effects apply to allies when you use a non-damaging base.
- **[Spellcraft Deliveries](<Spellcraft-Deliveries>)** are the spells you cast from your hotbar. They determine how your spell reaches its targets, such as through a projectile, a melee attack, or an area of effect. Additional targets and larger areas cost more Mana.
- **[<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration.png" height="25" width="25" align="top" alt="Spellcraft Power" />Spellcraft Power](<Spellcrafter#spellcraft-power>)** toggles spend extra Mana to increase damage or healing, or to apply a stronger version of an effect.
- **[<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="25" width="25" align="top" alt="Spellcraft Focus" />Spellcraft Focus](<Spellcrafter#spellcraft-focus>)** is a passive toggle that makes your spell effects last much longer for 1 extra Mana. You can maintain only one focused effect at a time through a status similar to Concentration.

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
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_1.png" height="25" width="25" align="top" alt="Spellcraft Power I" />I](<Spellcrafter#spellcraft-power-i>) | 1 | 1 | 1d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_2.png" height="25" width="25" align="top" alt="Spellcraft Power II" />II](<Spellcrafter#spellcraft-power-ii>) | 3 | 2 | 2d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_3.png" height="25" width="25" align="top" alt="Spellcraft Power III" />III](<Spellcrafter#spellcraft-power-iii>) | 5 | 3 | 3d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_4.png" height="25" width="25" align="top" alt="Spellcraft Power IV" />IV](<Spellcrafter#spellcraft-power-iv>) | 7 | 4 | 4d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_5.png" height="25" width="25" align="top" alt="Spellcraft Power V" />V](<Spellcrafter#spellcraft-power-v>) | 9 | 5 | 5d8 |
| [<img src="Game/ControllerUIIcons/skills_png/Action_Mag_SpellSlotRestoration_6.png" height="25" width="25" align="top" alt="Spellcraft Power VI" />VI](<Spellcrafter#spellcraft-power-vi>) | 11 | 6 | 6d8 |

<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_IronMind.png" height="40" width="40" align="left" alt="" />

#### Spellcraft Focus

For 1 more [<img src="Game/ActionResources_c/Icons/ArcaneRecoveryPoint.png" height="25" width="25" align="top" alt="Mana" />Mana](<Spellcrafter#mana>) per spell, your Spellcraft effects last much longer (usually 10 turns) as long as you keep Focusing on them, which behaves like [<img src="Game/Tooltips/ico_concentration.png" height="25" width="25" align="top" alt="Concentration" />Concentration](<https://bg3.wiki/wiki/Concentration>). When you lose Focus, the effect ends by the end of your next turn. You can end it immediately with [<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_MageSlayer_BreakConcentration.png" height="25" width="25" align="top" alt="End Focus" />End Focus](<Spellcrafter#end-focus>).

<img src="Game/ControllerUIIcons/skills_png/PassiveFeature_MageSlayer_BreakConcentration.png" height="40" width="40" align="left" alt="" />

##### End Focus

Stop Focusing, immediately ending the Spellcraft effect you were Focusing on.
