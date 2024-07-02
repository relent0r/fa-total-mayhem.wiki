"Dominion": Tech 1 Advanced Rapid-Fire Artillery
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Dominion unit icon" /><img align="right" src="icons/strategicicons/icon_structure1_artillery_rest.png" title="icon_structure1_artillery" />Dominion<br />Tech 1 Advanced Rapid-Fire Artillery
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT1ADVART/BRMT1ADVART_unit.bp"><code>brmt1advart</code></a></td>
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
            <td><img src="icons/health.png" title="Health" /> 2200</td>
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
            <td><img src="icons/mass.png" title="Mass" /> 1000</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>1250 (<a href="#construction">Details</a>)</td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Vision radius:</strong></td>
            <td> <span title="0.44 km, 0.27 mi">22 (440 m)</span></td>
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
            <td><img src="icons/health.png" title="Health" /> 1980<br /><img src="icons/mass.png" title="Mass" /> 810</td>
        </tr>
    </tbody>
</table>

"Dominion" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 1 advanced rapid-fire artillery unit.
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
* <img src="icons/time.png" title="Time" /> 04:10 ‒ <img src="icons/energy.png" title="Energy" /> 40/s ‒ <img src="icons/mass.png" title="Mass" /> 4/s — Built by Tech 1 Engineer
* <img src="icons/time.png" title="Time" /> 01:36 ‒ <img src="icons/energy.png" title="Energy" /> 104/s ‒ <img src="icons/mass.png" title="Mass" /> 10/s — Built by Tech 2 Engineer
* <img src="icons/time.png" title="Time" /> 00:22 ‒ <img src="icons/energy.png" title="Energy" /> 448/s ‒ <img src="icons/mass.png" title="Mass" /> 45/s — Built by Tech 3 Support Armored Command Unit
* <img src="icons/time.png" title="Time" /> 00:38 ‒ <img src="icons/energy.png" title="Energy" /> 260/s ‒ <img src="icons/mass.png" title="Mass" /> 26/s — Built by Tech 3 Engineer
* <img src="icons/time.png" title="Time" /> 02:05 ‒ <img src="icons/energy.png" title="Energy" /> 80/s ‒ <img src="icons/mass.png" title="Mass" /> 8/s — Built by Armored Command Unit
* <img src="icons/time.png" title="Time" /> 3472:13:20 ‒ <img src="icons/energy.png" title="Energy" /> 0/s ‒ <img src="icons/mass.png" title="Mass" /> 0/s — Built by Build Bot Effect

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
            <td><a href="Projectiles#brmt-2hvy-2proj"><code>BRMT2HVY2proj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>50 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>125 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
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
            <td> <span title="1700 m, 1.06 mi">85 (1.7 km)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Min range:</strong></td>
            <td> <span title="0.10 km, 0.06 mi">5 (100 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 5.0s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 50 (50/s for 1s)</td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 3 kills gives: <img src="icons/health.png" title="Health" /> +220 (+0/s)
2. 6 kills gives: <img src="icons/health.png" title="Health" /> +440 (+0/s)
3. 9 kills gives: <img src="icons/health.png" title="Health" /> +660 (+0/s)
4. 12 kills gives: <img src="icons/health.png" title="Health" /> +880 (+2/s)
5. 15 kills gives: <img src="icons/health.png" title="Health" /> +1100 (+4/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH1">TECH1</a> · 
<a href="_categories.ARTILLERY">ARTILLERY</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
