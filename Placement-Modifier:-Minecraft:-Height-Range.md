#### Table of Contents

1. [Description](#description)
2. [Settings](#Settings)
    1. [Height](#height)
3. [Example Settings](#example-settings)
4. [File Configuration](#file-configuration)

## Description

**Key:** `minecraft:height_range`

The height range placement modifier will take a location and outputs the locations with the y value set to the one of
the height range setting.

## Settings

### Height

**Value-Type:** [Integer](https://github.com/DerFrZocker/Ore-Control/wiki/Value-Type:-Integer)
<br>
**Value-Range:** (-∞, ∞)

The height determines to which value the y-axis of the location should be set. In vanilla this setting is usually used
with the `feature:trapezoid_integer` or `feature:uniform_integer` value type.

## Example Settings

**Example features with `feature:trapezoid_integer` as height setting value type:**
<table role="table">
<thead>
  <tr>
    <th align="center" rowspan="2">Feature</th>
    <th align="center" colspan="3">Heigt</th>
  </tr>
  <tr>
    <th align="center">Min Inclusive</th>
    <th align="center">Max Inclusive</th>
    <th align="center">Plateau</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><code>minecraft:ore_ancient_debris_large</code></td>
    <td align="center">8</td>
    <td align="center">24</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_coal_lower</code></td>
    <td align="center">0</td>
    <td align="center">192</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_copper</code></td>
    <td align="center">-16</td>
    <td align="center">112</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_iron_middle</code></td>
    <td align="center">-24</td>
    <td align="center">56</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_emerald</code></td>
    <td align="center">-16</td>
    <td align="center">480</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_gold</code></td>
    <td align="center">-64</td>
    <td align="center">32</td>
    <td align="center">0</td>
  </tr>
</tbody>
</table>

**Example features with `feature:uniform_integer` as height setting value type:**

<table>
<thead>
  <tr>
    <th align="center" rowspan="2">Feature</th>
    <th align="center" colspan="2">Heigt</th>
  </tr>
  <tr>
    <th align="center">Min Inclusive</th>
    <th align="center">Max Inclusive</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><code>minecraft:ore_blackstone</code></td>
    <td align="center">5</td>
    <td align="center">31</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_gold_lower</code></td>
    <td align="center">-64</td>
    <td align="center">-48</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_granite_upper</code></td>
    <td align="center">64</td>
    <td align="center">128</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_diamond</code></td>
    <td align="center">-80</td>
    <td align="center">80</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_gravel_nether</code></td>
    <td align="center">5</td>
    <td align="center">41</td>
  </tr>
  <tr>
    <td><code>minecraft:ore_magma</code></td>
    <td align="center">27</td>
    <td align="center">36</td>
  </tr>
</tbody>
</table>

## File Configuration

**Configuration**

```json
"height": <integer value>,
"placement_modifier_type": "minecraft:height_range"
```

**Full Example**

```json
"placement_modifier_configurations": [
  {
    "height": {
      "height_range_type": "feature:fixed_double_to_integer",
      "value": 2.0
    },
    "placement_modifier_type": "minecraft:height_range"
  }
]
```