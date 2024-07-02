"Sabertooth": Tech 2 Heavy Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Sabertooth unit icon" /><img align="right" src="icons/strategicicons/icon_structure2_directfire_rest.png" title="icon_structure2_directfire" />Sabertooth<br />Tech 2 Heavy Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT2PD/BRMT2PD_unit.bp"><code>brmt2pd</code></a></td>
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
            <td><img src="icons/health.png" title="Health" /> 3300</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 10000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 950</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1100 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr>
            <td align="right"><strong>Build rate:</strong></td>
            <td><img src="icons/build.png" title="Build" /> 13.01</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="1000 m, 0.62 mi">50 (1 km)</span></td>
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
            <td><img src="icons/health.png" title="Health" /> 2970<br /><img src="icons/mass.png" title="Mass" /> 769.5</td>
        </tr>
    </tbody>
</table>

"Sabertooth" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 2 heavy point defense unit.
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

* <span title="error:description">Directfire</span>
* <span title="Can build a unit to replace itself">Upgradeable</span>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 01:24 ‒ <img src="icons/energy.png" title="Energy" /> 118/s ‒ <img src="icons/mass.png" title="Mass" /> 11/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:19 ‒ <img src="icons/energy.png" title="Energy" /> 509/s ‒ <img src="icons/mass.png" title="Mass" /> 48/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 00:33 ‒ <img src="icons/energy.png" title="Energy" /> 295/s ‒ <img src="icons/mass.png" title="Mass" /> 28/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 01:50 ‒ <img src="icons/energy.png" title="Energy" /> 91/s ‒ <img src="icons/mass.png" title="Mass" /> 9/s — Built by Armored Command Unit

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Engineering
It can be upgraded into the <a href="BRMT3PD">Tech 3 Heavy Point Defense</a>.


### Weapons
<details>
<summary>Gauss Cannon</summary>
<p>
    <table>
        <tr>
            <td align="right"><strong>Target type:</strong></td>
            <td><code>RULEWTT_Unit</code><br />(Anti-Surface)</td>
        </tr>
        <tr>
            <td align="right"><strong>Projectile:</strong></td>
            <td><a href="Projectiles#brmt-1extan-kproj"><code>BRMT1EXTANKproj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>150 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>150 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td> <span title="0.04 km, 0.02 mi">2 (40 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage type:</strong></td>
            <td><code>Normal</code></td>
        </tr>
        <tr>
            <td align="right"><strong>Max range:</strong></td>
            <td> <span title="1200 m, 0.75 mi">60 (1.2 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td>0</td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 1.0s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 5 kills gives: <img src="icons/health.png" title="Health" /> +330 (+2/s)
2. 10 kills gives: <img src="icons/health.png" title="Health" /> +660 (+4/s)
3. 15 kills gives: <img src="icons/health.png" title="Health" /> +990 (+6/s)
4. 20 kills gives: <img src="icons/health.png" title="Health" /> +1320 (+8/s)
5. 25 kills gives: <img src="icons/health.png" title="Health" /> +1650 (+10/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH2">TECH2</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
