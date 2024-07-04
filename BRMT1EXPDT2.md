"Pen MK2": Tech 1 Experimental Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Pen MK2 unit icon" /><img align="right" src="icons/strategicicons/icon_experimental_generic_rest.png" title="icon_experimental_generic" />Pen MK2<br />Tech 1 Experimental Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT1EXPDT2/BRMT1EXPDT2_unit.bp"><code>brmt1expdt2</code></a></td>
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
            <td><img src="icons/health.png" title="Health" /> 4600</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 19000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 1500</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1400 (<a href="#construction">Details</a>)</td>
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
            <td><img src="icons/health.png" title="Health" /> 4140<br /><img src="icons/mass.png" title="Mass" /> 1215</td>
        </tr>
    </tbody>
</table>

"Pen MK2" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 1 experimental point defense unit.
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

* <span title="Can shoot aircraft, including high-altitude air">Anti-Air</span>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 01:47 ‒ <img src="icons/energy.png" title="Energy" /> 28/s ‒ <img src="icons/mass.png" title="Mass" /> 0/s — Upgrade from <a href="BRMT1EXPD">Tech 1 Experimental Point Defense</a>
* <img src="icons/time.png" title="Time" /> 01:47 ‒ <img src="icons/energy.png" title="Energy" /> 176/s ‒ <img src="icons/mass.png" title="Mass" /> 14/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:25 ‒ <img src="icons/energy.png" title="Energy" /> 760/s ‒ <img src="icons/mass.png" title="Mass" /> 60/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 00:43 ‒ <img src="icons/energy.png" title="Energy" /> 441/s ‒ <img src="icons/mass.png" title="Mass" /> 35/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 02:20 ‒ <img src="icons/energy.png" title="Energy" /> 136/s ‒ <img src="icons/mass.png" title="Mass" /> 11/s — Built by Armored Command Unit

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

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
            <td>352 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>116 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage instances:</strong></td>
            <td>2 beams<br />5 beam collisions</td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="1000 m, 0.62 mi">50 (1 km)</span></td>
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

1. 12 kills gives: <img src="icons/health.png" title="Health" /> +460 (+4/s)
2. 24 kills gives: <img src="icons/health.png" title="Health" /> +920 (+8/s)
3. 36 kills gives: <img src="icons/health.png" title="Health" /> +1380 (+12/s)
4. 48 kills gives: <img src="icons/health.png" title="Health" /> +1840 (+15/s)
5. 60 kills gives: <img src="icons/health.png" title="Health" /> +2300 (+19/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH1">TECH1</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
