## `account`
| column        |
|---------------|
| id            |
| session_token |

## `starship`
| column              |
|---------------------|
| id                  |
| name                |
| tier                |

* has_many expansion_bays
* has_many weapon_mounts
* has_one drift_engine
* etc

## `weapon_mount`
| column      |
|-------------|
| id          |
| starship_id |
| arc         |
| mount_id    |
| weapon_id   |

## `expansion_bay`
| column      |
|-------------|
| id          |
| starship_id |
| name        |
| pcu         |
| bp_cost     |

## `frame`
| column           |
|------------------|
| id               |
| starship_id      |
| size             |
| maneuverability  |
| hp               |
| dt               |
| ct               |
| size             |
| min_crew         |
| max_crew         |
| bp_cost          |

* has_many weapon_mounts

## `armor`
| column           |
|------------------|
| id               |
| starship_id      |
| name             |
| ac_bonus         |
| temp_hp          |  
| bp_cost*         |

* Note: bp_cost multiplied by size category

## `reinforced_bulkhead`
| column        |
|---------------|
| id            |
| type          |
| starship_id   |
| fortification |
| bp_cost*      |

* Note: multiplied by size category

## `fortified_hull`
| column        |
|---------------|
| id            |
| starship_id   |
| material      |
| ct_bonus*     |
| bp_cost*      |

* Note: multiplied by size category

## `computer`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| bonus         |
| nodes         |
| pcu           |
| bp_cost       |

## `crew_quarters`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| bp_cost       |

## `defensive_countermeasures`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| tl_bonus      |
| pcu           |
| bp_cost       |

## `drift_engine`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| engine_rating |
| min_pcu       |
| max_size      |
| bp_cost*      |

* Multiplied by size category

## `power_core`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| size          |
| pcu           |
| bp_cost       |

## `sensor`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| range         |
| modifier      |
| bp_cost       |

## `shield`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| total_sp      |
| regeneration  |
| dv            |
| ac            |
| tl            |
| pcu           |
| bp_cost       |

## `thruster`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| size          |
| speed         |
| mod           |
| pcu           |
| bp_cost       |

## `weapon`
| column        |
|---------------|
| id            |
| starship_id   |
| name          |
| type          |
| range         |
| category      |
| speed         |
| damage        |
| pcu           |
| bp_cost       |

* has_many special_properties

## `special_property`
| column | 
|--------|
| id     |
| name   |
| link   |
