"Ace": Tech 2 Heavy Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Ace unit icon" /><img align="right" src="icons/strategicicons/icon_structure2_directfire_rest.png" title="icon_structure2_directfire" />Ace<br />Tech 2 Heavy Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRNT2PD2/BRNT2PD2_unit.bp"><code>brnt2pd2</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>Faction:</strong></td>
            <td><a href="_categories.UEF">UEF</a></td>
        </tr>
        <tr>
            <td align="right"><strong>Tech level:</strong></td>
            <td><img src="icons/T2.png" title="Tech 2" /> 2</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Health:</strong></td>
            <td><img src="icons/health.png" title="Health" /> 3500</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 11000</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 900</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1000 (<a href="#construction">Details</a>)</td>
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
            <td><img src="icons/health.png" title="Health" /> 3150<br /><img src="icons/mass.png" title="Mass" /> 729</td>
        </tr>
    </tbody>
</table>

"Ace" is a UEF structure unit included in *Total Mayhem*.
It is classified as a tech 2 heavy point defense unit.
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
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 01:16 ‒ <img src="icons/energy.png" title="Energy" /> 143/s ‒ <img src="icons/mass.png" title="Mass" /> 12/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:57 ‒ <img src="icons/energy.png" title="Energy" /> 193/s ‒ <img src="icons/mass.png" title="Mass" /> 16/s — Built by "Sparky": Tech 2 Field Engineer
* <img src="icons/time.png" title="Time" /> 00:17 ‒ <img src="icons/energy.png" title="Energy" /> 616/s ‒ <img src="icons/mass.png" title="Mass" /> 50/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 00:30 ‒ <img src="icons/energy.png" title="Energy" /> 358/s ‒ <img src="icons/mass.png" title="Mass" /> 29/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 00:28 ‒ <img src="icons/energy.png" title="Energy" /> 385/s ‒ <img src="icons/mass.png" title="Mass" /> 32/s — Built by "C-D3 "Rover-3"": Tech 3 Engineering Drone
* <img src="icons/time.png" title="Time" /> 01:40 ‒ <img src="icons/energy.png" title="Energy" /> 110/s ‒ <img src="icons/mass.png" title="Mass" /> 9/s — Built by Armored Command Unit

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
            <td><a href="Projectiles#brnt-2b-tproj"><code>BRNT2BTproj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>217 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>65 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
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
            <td>Once every 0.3s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 10 kills gives: <img src="icons/health.png" title="Health" /> +350 (+2/s)
2. 20 kills gives: <img src="icons/health.png" title="Health" /> +700 (+4/s)
3. 30 kills gives: <img src="icons/health.png" title="Health" /> +1050 (+6/s)
4. 40 kills gives: <img src="icons/health.png" title="Health" /> +1400 (+8/s)
5. 50 kills gives: <img src="icons/health.png" title="Health" /> +1750 (+10/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.UEF">UEF</a> · 
<a href="_categories.TECH2">TECH2</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
