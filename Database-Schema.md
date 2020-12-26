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
| frame_id            |
| armor_id            |
| computer_id         |
| crew_quarters_id    |
| countermeasures_id  |
| drift_engine_id     |
| power_core_id       |
| thrusters_id        |
| crew_quarters_id    |
| security_id         |
| sensors_id          |
| shields_id          |

* has_many expansion_bays
* has_many weapon_mounts

## `weapon_mount`
| column      |
|-------------|
| id          |
| starship_id |
| arc         |
| mount_id    |
| weapon_id   |

## `expansion_bay`
| column           |
|------------------|
| id               |
| starship_id      |
| expansion_bay_id |

## `frame`
| column           |
|------------------|
| id               |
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

## armor
| column   |
|----------|
| id       |
| name     |
| ac_bonus |
| temp_hp  |  
| bp_cost* |

* Note: bp_cost multiplied by size category

## reinforced_bulkhead
| column        |
|---------------|
| id            |
| type          |
| fortification |
| bp_cost*      |

* Note: multiplied by size category

## fortified_hull
| column        |
|---------------|
| id            |
| material      |
| ct_bonus*     |
| bp_cost*      |

* Note: multiplied by size category

## computer
| column        |
|---------------|
| id            |
| name          |
| bonus         |
| nodes         |
| pcu           |
| bp_cost       |

## crew_quarters
| column        |
|---------------|
| id            |
| name          |
| bp_cost       |

## defensive_countermeasures
| column        |
|---------------|
| id            |
| name          |
| tl_bonus      |
| pcu           |
| bp_cost       |

## drift_engine
| column        |
|---------------|
| id            |
| name          |
| engine_rating |
| min_pcu       |
| max_size      |
| bp_cost*      |

* Multiplied by size category