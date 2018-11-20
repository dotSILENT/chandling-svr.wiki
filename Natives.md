# List of natives

#### GetHandlingAttribType`(CHandlingAttrib:attribute)`
>* **Parameters**
>    * `attribute` The handling attribute
>* **Returns**
>    * Attribute type (CHandlingAttribType enum) or TYPE_NONE on failure

Returns the type of the handling attribute, can be used for example when fetching data from a database, to know which function to call.

***

#### IsPlayerUsingCHandling`(playerid)`
>* **Parameters**
>    * `playerid` The id of the player
>* **Returns**
>    * `true` if player has the chandling plugin or `false` if not

Checks if the player is capable of handling modifications. Although it should work already under `OnPlayerConnect`, I don't advise using it that early (it should be okay though).

***

#### ResetModelHandling`(modelid)`
>* **Parameters**
>    * `modelid` Vehicle model id
>* **Returns**
>    *  `false` on failure or when model has no handling modifications, `true` otherwise

Resets the handling for a particular model to it's defaults
* **IMPORTANT:** This also resets the handling for every vehicle of the same model

***

#### ResetVehicleHandling`(vehicleid)`
>* **Parameters**
>    * `vehicleid` ID of the vehicle
>* **Returns**
>    * `false` on failure or when vehicle has no handling modifications, `true` otherwise

Resets the handling for a particular vehicle to it's current model handling (including the modifications of the model handlig)

***

#### SetVehicleHandlingFloat`(vehicleid, CHandlingAttrib:attribute, Float:value)`
>* **Parameters**
>    * `vehicleid` ID of the vehicle
>    * `attribute` Handling attribute to set
>    * `value` Value to set
>* **Returns**
>    * `false` on failure, `true` on success

Sets a handling attribute of specified vehicle to a float value (use it only for attributes of **TYPE_FLOAT**)

***