# Incoming RPCs

## Actors

* ### ShowActor - ID: 171
> **Parameters:** WORD wActorID, int SkinID, float X, float Y, float Z, float Angle, float Health

* ### HideActor - ID: 172
> **Parameters:** WORD wActorID

* ### ApplyActorAnimation - ID: 173
> **Parameters:** WORD wActorID, BYTE AnimLibLength, char AnimLib[], BYTE AnimNameLength, char AnimName[], float fDelta, float fDelta, bool loop, bool lockx, bool locky, bool freeze, int time

* ### ClearActorAnimation - ID: 174
> **Parameters:** WORD wActorID

* ### SetActorFacingAngle - ID: 175
> **Parameters:** WORD wActorID, float angle

* ### SetActorPos - ID: 176
> **Parameters:** WORD wActorID, float x, float y, float z

* ### SetActorFacingAngle - ID: 178
> **Parameters:** WORD wActorID, float health

## Attached Objects

* ### SetPlayerAttachedObject - ID: 113
> **Parameters:** WORD playerid, int Index, bool create, int Model, int bone, float fOffsetX, float fOffsetY, float fOffsetZ, float fRotX, float fRotY, float fRotZ, float fScaleX, float fScaleY, float fScaleZ, DWORD materialcolor1, DWORD materialcolor2

>**Additional Information:** This RPC can be used to Attach/Remove objects from players. To attach, the 3rd parameter (bool create) must be true. To remove, send the first three parameters only and make sure the 3rd one is false.

## Chat Bubble

* ### ChatBubble - ID: 59
> **Parameters:** DWORD playerid, DWORD color, float drawDistance, DWORD expiretime, byte textLength, char text[]

## Gang Zones

* ### AddGangZone - ID: 108
> **Parameters:** WORD wGangZoneID, float min_x, float min_y, float max_x, float max_y

* ### GangZoneDestroy - ID: 120
> **Parameters:** WORD wGangZoneID

* ### GangZoneFlash - ID: 121
> **Parameters:** WORD wGangZoneID, DWORD color

* ### GangZoneStopFlash - ID: 85
> **Parameters:** WORD wGangZoneID

## Map Icons

* ### RemovePlayerMapIcon - ID: 144
> **Parameters:** BYTE bIconID

## Name Tags

* ### ShowPlayerNameTag - ID: 80
> **Parameters:** WORD wPlayerID, BYTE show

## Objects

* ### SelectObject - ID: 27
> **Parameters:** WORD wObjectID

* ### CancelEdit - ID: 28
> **Parameters:** WORD wPlayerID

* ### SetObjectPos - ID: 45
> **Parameters:** WORD wObjectID, float x, float y, float z

* ### SetObjectRotation - ID: 46
> **Parameters:** WORD wObjectID, float rotX, float rotY, float rotZ

* ### DestroyObject - ID: 47
> **Parameters:** WORD wObjectID

* ### StopObject - ID: 122
> **Parameters:** WORD wObjectID

## Pickups

* ### CreatePickup - ID: 95
> **Parameters:** DWORD dPickupID, DWORD dModelID, DWORD dSpawnType, float x, float y, float z

## Spectate

* ### SpectatePlayer - ID: 126
> **Parameters:** WORD wPlayerID, byte bSpecCamType

* ### SpectateVehicle - ID: 127
> **Parameters:** WORD wVehicleID, byte bSpecCamType

## Stunt Bonus

* ### EnableStuntBonus - ID: 104
> **Parameters:** BYTE enable

## TextDraws

* ### SelectTextDraw - ID: 83
> **Parameters:** DWORD color, BYTE enable

>**Additional Information:** This RPC can be used to enable/disable TextDraw selection for clickable TextDraws. Use 1 to enable and 0 to disable.

* ### TextDrawSetString - ID: 105
> **Parameters:** WORD wTextDrawID, BYTE TextLength, char[] Text

* ### ShowTextDraw - ID: 134
> **Parameters:** WORD wTextDrawID, int flags, float LetterWidth, float LetterHeight, int LetterColor, float LineWidth, float LineHeight, int BoxColor, int Shadow, int Outline, int BackgroundColor, int selectable, float positionX, float positionY, int PreviewModelID, float PreviewModelRotX, float PreviewModelRotY, float PreviewModelRotZ, float PreviewModelZoom, int color, char[] text

* ### HideTextDraw - ID: 135
> **Parameters:** WORD wTextDrawID

## Vehicles

* ### RemoveVehicleComponent - ID: 57
> **Parameters:** WORD wVehicleID, WORD wComponentID

* ### LinkVehicleToInterior - ID: 65
> **Parameters:** WORD wVehicleID, BYTE bInteriorID

* ### PutPlayerInVehicle - ID: 70
> **Parameters:** DWORD dVehicleID, BYTE bSeatID

* ### RemovePlayerFromVehicle - ID: 71
> **Parameters:** There are no parameters, just send this RPC to the player you wish to remove from a vehicle.

* ### UpdateVehicleDamageStatus - ID: 106
> **Parameters:** WORD wVehicleID, DWORD panels, DWORD doors, BYTE lights, BYTE tires

* ### SetVehicleNumberPlate - ID: 123
> **Parameters:** WORD wVehicleID, BYTE PlateLength, char[] PlateText

* ### SetVehicleHealth - ID: 147
> **Parameters:** WORD wVehicleID, float Health

* ### SetVehiclePos - ID: 159
> **Parameters:** WORD wVehicleID, float x, float y, float z

* ### SetVehicleZAngle - ID: 160
> **Parameters:** WORD wVehicleID, float Angle

* ### SetVehicleParams - ID: 161
> **Parameters:** WORD wVehicleID, byte bObjective, byte bDoorsLocked

* ### WorldVehicleAdd - ID: 164
> **Parameters:** WORD wVehicleID, int ModelID, float X, float Y, float Z, float Rot, int respawntime,
byte SyrenEnabled, int interior, int color1, int color2

* ### WorldVehicleRemove - ID: 165
> **Parameters:** WORD wVehicleID

## 3D Text Labels

* ### Update3DTextLabel - ID: 58
> **Parameters:** WORD wLabelID

# Outcoming RPCs

## ClientCheck - 103
> **Parameters:** DWORD arg, BYTE type, BYTE response
