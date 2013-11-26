RTCW-SP engine features missing from Spearmint. Probably incomplete.

See [[RTCW-MP]] and [[EnemyTerritory]].

## Additional API calls
* More sound VM API calls.

* G_BOT_ALLOCATE_CLIENT (modified argument list, takes clientNum) // ZTM: for spearmint it would be a entity/playerNum.
  * ZTM: should it give clientNum and playerNum? or does clientNum (aka connectionNum in game VM) not matter?

## Bot AAS Support

* Missing support for new AAS version and loading multiple AAS files at once

## Renderer
* Need to handle all the new 'map'-like keyword names... compmap (compressed map) and whatnot iirc.
* I haven't reviewed the SP renderer very much yet.
