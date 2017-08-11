## Authentication
### Create new player
    player_create=1
        app_version=

### Google authentication
    auth_google_new
        authCode=
        app_version=

### Set pair Google ID and server ID
    auth_pair_google_new
        id_player=
        authCode=
        app_version=
        session_id=

### Server authentication
    auth_id_password
        id_player=
        password=
        app_version=

***

## Managing own network
### Get network for maintenance
    net_get_for_maintenance=1
        id_player=
        app_version=
        session_id=

### Set own readme message
    player_set_readme
        id=
        text=
        app_version=
        session_id=

***

## Actions at world map
### Get world
    player_get_world=1
        id=
        id_country=
        app_version=
        session_id=

### Get new targets
    player_get_new_targets=1
        id=
        app_version=
        session_id=

### Get goals
    goal_by_player
        id_player=
        app_version=
        session_id=

### Goal update
    goal_update
        id=
        record=
        app_version=
        session_id=

***

## Attacking the network
### Get network for attack
    net_get_for_attack=1
        id_target=
        id_attacker=
        app_version=
        session_id=

### Leave network
    net_leave=1
        id_attacker=
        id_target=
        app_version=
        session_id=

### Fight process update
    fight_update_running=1
        attackerID=
        targetID=
        goldMainLoot=
        bcMainLoot=
        nodeIDsList=
        nodeLootValues=
        attackSuccess=
        usedProgramsList=
        app_version=
        session_id=

### Fight finish (POST)
    fight=1
        attackerID=
        targetID=
        goldMainLoot=
        bcMainLoot=
        nodeIDsList=
        nodeLootValues=
        attackSuccess=
        usedProgramsList=
        summaryString=
        replayVersion=
        keepLock=
        app_version=
        session_id=

### Set readme message after fight
    player_set_readme_fight
        id_attacker=
        id_target=
        text=
        app_version=
        session_id=

***

## Basic data
### Get settings list
    app_setting_get_list=1
        app_version=

***

## Miscellaneous
### Check connectivity
    check_connectivity=1
        app_version=
        session_id=