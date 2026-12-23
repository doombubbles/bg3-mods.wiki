# **[View the Full Wiki Here](<Death-Knight>)**



**Death Knight** is a new character class added in this mod adapted from the World of Warcraft class of the same name. I was inspired to create this by [VivaSortiara](https://www.nexusmods.com/baldursgate3/users/187617384)'s [Death Knight Class](https://www.nexusmods.com/baldursgate3/mods/1725) mod. I liked some of their ideas but personally wanted a version that was changed more significantly from WoW to more match the mechanics and vibes of BG3 / DnD 5e Classes. This included things like not having a 0-100 resource like Runic Power, not having direct percentage proc chances, using actual BG3 art style for all the icons, incorporating existing 5e spells, etc.

The end result is a Martial class that can utilize it's unique Rune resource to empower its attacks or to cast powerful spells. It has the most overall similarity with Paladin, Warlock, and Way of the Four Elements Monk.

<img align="right" alt="Death Knight Class Icon" height="150" width="150" src="images/ClassIcons/DeathKnight.png" />

Death Knights use Strength (or Dexterity) for their attacks, and Intelligence for their casting.

<h3>

> "You were raised from death to be a servant of a tyrant Lich, but have broken free and now wield Runic might for your own aims."

</h3>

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
      <td><a href='Death-Knight#level-1'>1st</a></td>
      <td>
        <a href='Death-Knight#rune-casting'>Rune Casting</a>,
        <a href='Death-Knight#level-1'>Lichborne</a>
      </td>
      <td><div align="center">-</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td rowspan="3"><div align="center">1d4</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-2'>2nd</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Fighting_Style'>Fighting Style</a>,
        <a href='Death-Knight#runeforging'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_Runeforging.png" height="25" width="25" align="top" alt="Runeforging" />Runeforging</a>
      </td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-3'>3rd</a></td>
      <td>
        <a href='Death-Knight#level-3'>Choose a subclass</a>
      </td>
      <td><div align="center">3</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-4'>4th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a>,
        <a href='Death-Knight#level-4'>Subclass Feature</a>
      </td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
      <td rowspan="3"><div align="center">1d6</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-5'>5th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Extra_Attack'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_ExtraAttack.png" height="25" width="25" align="top" alt="Extra Attack" />Extra Attack</a>
      </td>
      <td><div align="center">5</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-6'>6th</a></td>
      <td>
        <a href='Death-Knight#level-6'>Subclass Feature</a>
      </td>
      <td><div align="center">6</div></td>
      <td><div align="center">3</div></td>
      <td><div align="center">1</div></td>
      <td><div align="center">1</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-7'>7th</a></td>
      <td>
        <a href='Death-Knight#rune-tap'><img src="images/ControllerIcons/skills_png/Action_DeathKnight_RuneTap.png" height="25" width="25" align="top" alt="Rune Tap" />Rune Tap</a>
      </td>
      <td><div align="center">7</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
      <td rowspan="3"><div align="center">1d8</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-8'>8th</a></td>
      <td>
        <a href='https://bg3.wiki/wiki/Feat'><img src="Game/ControllerUIIcons/skills_png/PassiveFeature_Generic.png" height="25" width="25" align="top" alt="Feat" />Feat</a>
      </td>
      <td><div align="center">8</div></td>
      <td><div align="center">4</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-9'>9th</a></td>
      <td>
        <a href='Death-Knight#will-of-the-necropolis'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_WillOfTheNecropolis.png" height="25" width="25" align="top" alt="Will of the Necropolis" />Will of the Necropolis</a>
      </td>
      <td><div align="center">9</div></td>
      <td><div align="center">5</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-10'>10th</a></td>
      <td>
        <a href='Death-Knight#level-10'>Subclass Feature</a>
      </td>
      <td><div align="center">10</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
      <td rowspan="3"><div align="center">1d10</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-11'>11th</a></td>
      <td>
        <a href='Death-Knight#rune-mastery'><img src="images/ControllerIcons/skills_png/PassiveFeature_DeathKnight_EmpowerRuneWeapon2.png" height="25" width="25" align="top" alt="Rune Mastery" />Rune Mastery</a>
      </td>
      <td><div align="center">11</div></td>
      <td><div align="center">6</div></td>
      <td><div align="center">2</div></td>
      <td><div align="center">2</div></td>
    </tr>
    <tr>
      <td><a href='Death-Knight#level-12'>12th</a></td>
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

## Rune Casting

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

## Runeforging

You gain the ability to engrave runes onto your weapons to enhance them with magical effects.

Runes do not have any effect if their wielders do not have the ability to **Runeforge**.

Runes are more powerful when forged on **[<img src="Icons/Textures/Icons/Icons_Items_2.DDS/Item_WPN_HUM_Longsword_Adamantine_A.png" height="25" width="25" align="top" alt="Runeblades" />Runeblades](<Death-Knight#runeblades>)**.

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
