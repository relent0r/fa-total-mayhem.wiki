"Coyote MK1": Tech 1 Heavy Point Defense
----
<table align="right">
    <thead>
        <tr>
            <th align="left" colspan="2">
                <img align="left" src="icons/units/unidentified_icon.png" title="Coyote MK1 unit icon" /><img align="right" src="icons/strategicicons/icon_structure1_directfire_rest.png" title="icon_structure1_directfire" />Coyote MK1<br />Tech 1 Heavy Point Defense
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
            <td><a href="https://github.com/FAForever/fa/mods/-total-mayhem/units/BRMT1PD/BRMT1PD_unit.bp"><code>brmt1pd</code></a></td>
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
            <td><img src="icons/health.png" title="Health" /> 1500</td>
        </tr>
        <tr>
            <td align="right"><strong>Armour:</strong></td>
            <td><code>Structure</code></td>
        </tr>
        <tr><td align="center" colspan="2"></td></tr>
        <tr>
            <td align="right"><strong>Energy cost:</strong></td>
            <td><img src="icons/energy.png" title="Energy" /> 2700</td>
        </tr>
        <tr>
            <td align="right"><strong>Mass cost:</strong></td>
            <td><img src="icons/mass.png" title="Mass" /> 300</td>
        </tr>
        <tr>
            <td align="right"><strong>Build time:</strong></td>
            <td>400 (<a href="#construction">Details</a>)</td>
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
            <td><img src="icons/health.png" title="Health" /> 1350<br /><img src="icons/mass.png" title="Mass" /> 243</td>
        </tr>
    </tbody>
</table>

"Coyote MK1" is a Cybran structure unit included in *Total Mayhem*.
It is classified as a tech 1 heavy point defense unit.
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

* <span title="Can build a unit to replace itself">Upgradeable</span>

### Adjacency
This unit counts as `SIZE4` for adjacency effects from other structures. This theoretically means that it can be surrounded by exactly 4 structures the size of a standard tech 1 power generator, which is accurate; meaning it can get the maximum intended buff effects. 

### Construction
Build times from the development branch of the game:
* <img src="icons/time.png" title="Time" /> 01:20 ‒ <img src="icons/energy.png" title="Energy" /> 34/s ‒ <img src="icons/mass.png" title="Mass" /> 4/s — Built by Tech 1 Engineer
* <img src="icons/time.png" title="Time" /> 00:40 ‒ <img src="icons/energy.png" title="Energy" /> 68/s ‒ <img src="icons/mass.png" title="Mass" /> 8/s — Built by Armored Command Unit
* <img src="icons/time.png" title="Time" /> 1111:06:40 ‒ <img src="icons/energy.png" title="Energy" /> 0/s ‒ <img src="icons/mass.png" title="Mass" /> 0/s — Built by Build Bot Effect

### Order capabilities
The following orders can be issued to the unit:
<table>
<td><img float="left" src="icons/orders/attack.png" title="Attack" /></td>
<td><img float="left" src="icons/orders/stop.png" title="Stop" /></td>
<td><img float="left" src="icons/orders/stand-ground.png" title="Fire State" /></td>
</table>

### Engineering
It can be upgraded into the <a href="BRMT1PDT2">Tech 1 Heavy Point Defense</a>.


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
            <td><a href="Projectiles#brmt-1exm-1proj"><code>BRMT1EXM1proj</code></a></td>
        </tr>
        <tr>
            <td align="right"><strong>DPS estimate:</strong></td>
            <td>80 <span title="Note: This only counts listed stats.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage:</strong></td>
            <td>40 <span title="Note: This doesn't count some scripted effects.">(<u>?</u>)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage radius:</strong></td>
            <td> <span title="0.02 km, 0.01 mi">1 (20 m)</span></td>
        </tr>
        <tr>
            <td align="right"><strong>Damage instances:</strong></td>
            <td>3 projectiles</td>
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
            <td align="right"><strong>Min range:</strong></td>
            <td>0</td>
        </tr>
        <tr>
            <td align="right"><strong>Firing cycle:</strong></td>
            <td>Once every 1.5s <span title="Note: This doesn't count additional delays such as charging, reloading, and others.">(<u>?</u>)</span></td>
        </tr>
    </table>
</p>
</details>


### Veteran levels
Note: Each veteran level buff replaces the previous by default; values are shown here as written.

1. 3 kills gives: <img src="icons/health.png" title="Health" /> +150 (+2/s)
2. 6 kills gives: <img src="icons/health.png" title="Health" /> +300 (+4/s)
3. 9 kills gives: <img src="icons/health.png" title="Health" /> +450 (+6/s)
4. 12 kills gives: <img src="icons/health.png" title="Health" /> +600 (+8/s)
5. 15 kills gives: <img src="icons/health.png" title="Health" /> +750 (+10/s)

<table align="center">
<td width="1215px">Categories : 
<a href="_categories.CYBRAN">CYBRAN</a> · 
<a href="_categories.TECH1">TECH1</a> · 
<a href="_categories.DIRECTFIRE">DIRECTFIRE</a> · 
<a href="_categories.STRUCTURE">STRUCTURE</a></td>
</table>
