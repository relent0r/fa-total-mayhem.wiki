"Spearhead": Tech 1 Anti-Navy Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/BRMT1ADVNAVYGUN_icon.png" title="Spearhead unit icon" /><img align="right" src="icons/strategicicons/icon_structure1_antinavy_rest.png" title="icon_structure1_antinavy" />Spearhead<br />Tech 1 Anti-Navy Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT1ADVNAVYGUN/BRMT1ADVNAVYGUN_unit.bp"><code>brmt1advnavygun</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td><a href="_categories.CYBRAN">Cybran</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T1.png" title="Tech 1" /> 1</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 8000</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 20000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 2000</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1800 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="560 m, 0.35 mi">28 (0.56 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Water vision radius:</strong></td>
            <td> <span title="0.20 km, 0.12 mi">10 (200 m)</span></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Motion type:</strong></td>
            <td><code>RULEUMT_None</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Buildable layers:</strong></td>
            <td>Land<br />water</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Weapons:</strong></td>
            <td>2 (<a href="#weapons">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Wreckage:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 7200<br /><img src="icons/mass.png" title="Mass" /> 1620</td>
        </tr>
    </tbody>
</table>

"Spearhead" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 1 anti-navy defense unit.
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

* <span title="Can target torpedo projectiles">Torpedo Defense</span>
* <span title="Buildable on land and on or in water">Aquatic</span>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 06:00 ‒ <img src="icons/energy.png" title="Energy" /> 56/s ‒ <img src="icons/mass.png" title="Mass" /> 6/s — Built by Tech 1 Engineer
* <img src="icons/time.png" title="Time" /> 02:18 ‒ <img src="icons/energy.png" title="Energy" /> 144/s ‒ <img src="icons/mass.png" title="Mass" /> 14/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:32 ‒ <img src="icons/energy.png" title="Energy" /> 622/s ‒ <img src="icons/mass.png" title="Mass" /> 62/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 00:55 ‒ <img src="icons/energy.png" title="Energy" /> 361/s ‒ <img src="icons/mass.png" title="Mass" /> 36/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 03:00 ‒ <img src="icons/energy.png" title="Energy" /> 111/s ‒ <img src="icons/mass.png" title="Mass" /> 11/s — Built by Armored Command Unit
* <img src="icons/time.png" title="Time" /> 5000:00:00 ‒ <img src="icons/energy.png" title="Energy" /> 0/s ‒ <img src="icons/mass.png" title="Mass" /> 0/s — Built by Build Bot Effect

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Weapons
<details>
<summary>Disintegrator Pulse Laser</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Unit</code><br />(Anti-Ship)</td>
        </tr>
        <tr>
            <td align="right"><strong>Projectile:</strong></td>
            <td><error: can't find projectile: /projectiles/CDFProtonCannon01/CDFProtonCannon01_proj.bp><code>CDFProtonCannon01</code></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>400 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>400 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td> <span title="0.04 km, 0.02 mi">2 (40 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage instances:</strong></td>
            <td>2 projectiles</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="2100 m, 1.30 mi">105 (2.1 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td> <span title="0.30 km, 0.19 mi">15 (300 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 2.0s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>
<details>
<summary>Anti Torpedo Solution</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Projectile</code><br />(Anti-torpedo)</td>
        </tr>
        <tr>
            <td align="right"><strong>Projectile:</strong></td>
            <td><error: can't find projectile: /projectiles/CIMAntiTorpedo01/CIMAntiTorpedo01_proj.bp><code>CIMAntiTorpedo01</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>2 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="700 m, 0.43 mi">35 (0.7 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td> <span title="0.10 km, 0.06 mi">5 (100 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 0.7s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 9 kills gives: <img src="icons/health.png" title="Health" /> +800 (+2/s)
2. 18 kills gives: <img src="icons/health.png" title="Health" /> +1600 (+4/s)
3. 27 kills gives: <img src="icons/health.png" title="Health" /> +2400 (+6/s)
4. 36 kills gives: <img src="icons/health.png" title="Health" /> +3200 (+8/s)
5. 45 kills gives: <img src="icons/health.png" title="Health" /> +4000 (+10/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH1">TECH1</a> · 
<a href="_categories.ANTINAVY">ANTINAVY</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
