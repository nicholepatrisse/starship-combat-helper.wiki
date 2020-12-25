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
