"Anode": Tech 2 Experimental Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Anode unit icon" /><img align="right" src="icons/strategicicons/icon_experimental_generic_rest.png" title="icon_experimental_generic" />Anode<br />Tech 2 Experimental Point Defense
            </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="right"><strong>Source:</strong></td>
            <td><a href="Total Mayhem">Total Mayhem</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Unit ID:</strong></td>
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT2EPD/BRMT2EPD_unit.bp"><code>brmt2epd</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td><a href="_categories.CYBRAN">Cybran</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T2.png" title="Tech 2" /> 2</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 15500 (+2/s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 130000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 5000</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>2900 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="680 m, 0.42 mi">34 (0.68 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Water vision radius:</strong></td>
            <td> <span title="0.20 km, 0.12 mi">10 (200 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Radar radius:</strong></td>
            <td> <span title="1700 m, 1.06 mi">85 (1.7 km)</span></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Motion type:</strong></td>
            <td><code>RULEUMT_None</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Buildable layers:</strong></td>
            <td>Land</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Weapons:</strong></td>
            <td>2 (<a href="#weapons">Details</a>)</td>
        </tr>
    </tbody>
</table>

"Anode" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 2 experimental point defense unit.
<p><error:buildable unit with no build description></p>

<details>
<summary>Contents</summary>

1. – <a href="#abilities">Abilities</a>
2. – <a href="#adjacency">Adjacency</a>
3. – <a href="#construction">Construction</a>
4. – <a href="#order-capabilities">Order capabilities</a>
5. – <a href="#weapons">Weapons</a>
6. – <a href="#veteran-levels">Veteran levels</a>
</details>

### Abilities
Hover over abilities to see effect descriptions.

* <span title="Can see blips of units not seen by vision that are on or above water">Radar</span>
* <span title="Has a death weapon">Volatile</span>
* <span title="Can shoot aircraft, including high-altitude air">Anti-Air</span>

### Adjacency
This unit counts as `SIZE16` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 16 structures the size of a standard tech 1 power generator, however it is actually smaller; meaning it receives 75.0% weaker buffs than a standard structure of the same skirt size. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 03:43 ‒ <img src="icons/energy.png" title="Energy" /> 583/s ‒ <img src="icons/mass.png" title="Mass" /> 22/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:51 ‒ <img src="icons/energy.png" title="Energy" /> 2510/s ‒ <img src="icons/mass.png" title="Mass" /> 97/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 01:29 ‒ <img src="icons/energy.png" title="Energy" /> 1457/s ‒ <img src="icons/mass.png" title="Mass" /> 56/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 04:50 ‒ <img src="icons/energy.png" title="Energy" /> 448/s ‒ <img src="icons/mass.png" title="Mass" /> 17/s — Built by Armored Command Unit

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Weapons
<details>
<summary>Ionized Plasma Cannon</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Unit</code><error:Weapon hits high alt air and other stuff></td>
        </tr>
        <tr>
            <td align="right"><strong>Projectile:</strong></td>
            <td><a href="Projectiles#brmt-2ep-dproj"><code>BRMT2EPDproj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>740 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>370 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td> <span title="0.01 km, 0.01 mi">0.5 (10 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="1300 m, 0.81 mi">65 (1.3 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td> <span title="0.10 km, 0.06 mi">5 (100 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 0.5s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>
<details>
<summary>Death Nuke</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Projectile:</strong></td>
            <td><error: can't find projectile: /effects/Entities/SCUDeath01/SCUDeath01_proj.bp><code>SCUDeath01</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>2400 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td> <span title="0.16 km, 0.10 mi">8 (160 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Flags:</strong></td>
            <td>Damage friendly</td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 25 kills gives: <img src="icons/health.png" title="Health" /> +1550 (+5/s)
2. 50 kills gives: <img src="icons/health.png" title="Health" /> +3100 (+10/s)
3. 75 kills gives: <img src="icons/health.png" title="Health" /> +4650 (+15/s)
4. 100 kills gives: <img src="icons/health.png" title="Health" /> +6200 (+16/s)
5. 125 kills gives: <img src="icons/health.png" title="Health" /> +7750 (+17/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH2">TECH2</a> · 
<a href="_categories.ANTIAIR">ANTIAIR</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
