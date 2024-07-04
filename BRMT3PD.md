"Tripple Threat": Tech 3 Heavy Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Tripple Threat unit icon" /><img align="right" src="icons/strategicicons/icon_structure3_directfire_rest.png" title="icon_structure3_directfire" />Tripple Threat<br />Tech 3 Heavy Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT3PD/BRMT3PD_unit.bp"><code>brmt3pd</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td><a href="_categories.CYBRAN">Cybran</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T3.png" title="Tech 3" /> 3</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 10000 (+4/s)</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 31000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 5800</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>3000 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="800 m, 0.50 mi">40 (0.8 km)</span></td>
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
            <td><img src="icons/health.png" title="Health" /> 9000<br /><img src="icons/mass.png" title="Mass" /> 4698</td>
        </tr>
    </tbody>
</table>

"Tripple Threat" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 3 heavy point defense unit.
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

* <span title="error:description">Directfire</span>

### Adjacency
This unit counts as `SIZE6` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 6 structures the size of a standard tech 1 power generator, however it is actually smaller; meaning it receives 33.3% weaker buffs than a standard structure of the same skirt size. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 03:50 ‒ <img src="icons/energy.png" title="Energy" /> 91/s ‒ <img src="icons/mass.png" title="Mass" /> 21/s — Upgrade from <a href="BRMT2PD">Tech 2 Heavy Point Defense</a>
* <img src="icons/time.png" title="Time" /> 00:53 ‒ <img src="icons/energy.png" title="Energy" /> 579/s ‒ <img src="icons/mass.png" title="Mass" /> 108/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 01:32 ‒ <img src="icons/energy.png" title="Energy" /> 336/s ‒ <img src="icons/mass.png" title="Mass" /> 63/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 05:00 ‒ <img src="icons/energy.png" title="Energy" /> 103/s ‒ <img src="icons/mass.png" title="Mass" /> 19/s — Built by Armored Command Unit

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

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
            <td><a href="Projectiles#brmt-3p-dproj"><code>BRMT3PDproj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>368 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>478 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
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
            <td> <span title="1700 m, 1.06 mi">85 (1.7 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td> <span title="0.10 km, 0.06 mi">5 (100 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 1.3s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 9 kills gives: <img src="icons/health.png" title="Health" /> +1000 (+12/s)
2. 18 kills gives: <img src="icons/health.png" title="Health" /> +2000 (+24/s)
3. 27 kills gives: <img src="icons/health.png" title="Health" /> +3000 (+36/s)
4. 36 kills gives: <img src="icons/health.png" title="Health" /> +4000 (+48/s)
5. 45 kills gives: <img src="icons/health.png" title="Health" /> +5000 (+60/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH3">TECH3</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
