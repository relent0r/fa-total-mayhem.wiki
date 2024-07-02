"Pen MK1": Tech 1 Experimental Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Pen MK1 unit icon" /><img align="right" src="icons/strategicicons/icon_experimental_generic_rest.png" title="icon_experimental_generic" />Pen MK1<br />Tech 1 Experimental Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT1EXPD/BRMT1EXPD_unit.bp"><code>brmt1expd</code></a></td>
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
            <td><img src="icons/health.png" title="Health" /> 5500</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 16000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 1500</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1400 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Build rate:</strong></td>
            <td><img src="icons/build.png" title="Build" /> 13.01</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="600 m, 0.37 mi">30 (0.6 km)</span></td>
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
            <td>Land</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Weapons:</strong></td>
            <td>1 (<a href="#weapons">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Wreckage:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 4950<br /><img src="icons/mass.png" title="Mass" /> 1215</td>
        </tr>
    </tbody>
</table>

"Pen MK1" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 1 experimental point defense unit.
<p><error:buildable unit with no build description></p>

<details>
<summary>Contents</summary>

1. – <a href="#abilities">Abilities</a>
2. – <a href="#adjacency">Adjacency</a>
3. – <a href="#construction">Construction</a>
4. – <a href="#order-capabilities">Order capabilities</a>
5. – <a href="#engineering">Engineering</a>
6. – <a href="#weapons">Weapons</a>
7. – <a href="#veteran-levels">Veteran levels</a>
</details>

### Abilities
Hover over abilities to see effect descriptions.

* <span title="Can shoot aircraft, including high-altitude air">Anti-Air</span>
* <span title="Can build a unit to replace itself">Upgradeable</span>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 04:40 ‒ <img src="icons/energy.png" title="Energy" /> 57/s ‒ <img src="icons/mass.png" title="Mass" /> 5/s — Built by Tech 1 Engineer
* <img src="icons/time.png" title="Time" /> 02:20 ‒ <img src="icons/energy.png" title="Energy" /> 114/s ‒ <img src="icons/mass.png" title="Mass" /> 11/s — Built by Armored Command Unit
* <img src="icons/time.png" title="Time" /> 3888:53:20 ‒ <img src="icons/energy.png" title="Energy" /> 0/s ‒ <img src="icons/mass.png" title="Mass" /> 0/s — Built by Build Bot Effect

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Engineering
It can be upgraded into the <a href="BRMT1EXPDT2">Tech 1 Experimental Point Defense</a>.


### Weapons
<details>
<summary>Microwave Laser</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Unit</code><error:Weapon hits high alt air and other stuff></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>136 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>90 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage instances:</strong></td>
            <td>5 beam collisions</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="800 m, 0.50 mi">40 (0.8 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 3.3s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 12 kills gives: <img src="icons/health.png" title="Health" /> +550 (+4/s)
2. 24 kills gives: <img src="icons/health.png" title="Health" /> +1100 (+8/s)
3. 36 kills gives: <img src="icons/health.png" title="Health" /> +1650 (+12/s)
4. 48 kills gives: <img src="icons/health.png" title="Health" /> +2200 (+15/s)
5. 60 kills gives: <img src="icons/health.png" title="Health" /> +2750 (+19/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH1">TECH1</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
