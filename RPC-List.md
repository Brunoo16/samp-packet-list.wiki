# Outcoming RPCs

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

* ### SetActorHealth - ID: 178
> **Parameters:** WORD wActorID, float health

## Attached Objects

* ### SetPlayerAttachedObject - ID: 113
> **Parameters:** WORD playerid, int Index, bool create, int Model, int bone, float fOffsetX, float fOffsetY, float fOffsetZ, float fRotX, float fRotY, float fRotZ, float fScaleX, float fScaleY, float fScaleZ, DWORD materialcolor1, DWORD materialcolor2

>**Additional Information:** This RPC can be used to Attach/Remove objects from players. To attach, the 3rd parameter (bool create) must be true. To remove, send the first three parameters only and make sure the 3rd one is false.

## Chat Bubble

* ### ChatBubble - ID: 59
> **Parameters:** DWORD playerid, DWORD color, float drawDistance, DWORD expiretime, byte textLength, char text[]

## Checkpoints

* ### DisableCheckpoint - ID: 37
> **Parameters:** There are no parameters, just send this RPC to the player you wish to disable the checkpoint.

* ### SetRaceCheckpoint - ID: 38
> **Parameters:** BYTE type, float X, float Y, float Z, float nextposX, float nextposY, float nextposZ, float radius

* ### DisableRaceCheckpoint - ID: 39
> **Parameters:** There are no parameters, just send this RPC to the player you wish to disable the checkpoint.

* ### SetCheckpoint - ID: 107
> **Parameters:** float x, float y, float z, float radius

## Gang Zones

* ### AddGangZone - ID: 108
> **Parameters:** WORD wGangZoneID, float min_x, float min_y, float max_x, float max_y

* ### GangZoneDestroy - ID: 120
> **Parameters:** WORD wGangZoneID

* ### GangZoneFlash - ID: 121
> **Parameters:** WORD wGangZoneID, DWORD color

* ### GangZoneStopFlash - ID: 85
> **Parameters:** WORD wGangZoneID

## Game Text

* ### ShowGameText - ID: 73
> **Parameters:** DWORD dStyle, DWORD dTime, DWORD dMessageLength, char Message[]

## Gravity

* ### SetGravity - ID: 146
> **Parameters:** float gravity

## Map Icons

* ### RemovePlayerMapIcon - ID: 144
> **Parameters:** BYTE bIconID

## Name Tags

* ### ShowPlayerNameTag - ID: 80
> **Parameters:** WORD wPlayerID, BYTE show

## Objects

* ### CreateObject - ID: 44
> **Parameters:** WORD wObjectID, int ModelID, float x, float y, float z, float rotx, float roty, float rotz, float DrawDistance, BYTE NoCameraCol, WORD attachedObject, WORD attachedVehicle, float AttachOffsetX, float AttachOffsetY, float AttachOffsetZ, float AttachRotX, float AttachRotY, float AttachRotZ, BYTE SyncRotation

>**Additional Information:** This RPC has multiple usages, such as determining if the object is attached to a vehicle or object. If you don't want this object to be attached to an object or vehicle, just make sure the parameters "attachedVehicle" or "attachedObject" have the value -1.

* ### AttachObjectToPlayer - ID: 75
> **Parameters:** WORD wObjectID, WORD wPlayerID, float x, float y, float z, float Rotx, float Roty, float Rotz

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
> **Parameters:** DWORD dPickupID, DWORD dModelID, DWORD dSpawnType, float x, float y, float z, int vworld

## Player

* ### ApplyPlayerAnimation - ID: 86
> **Parameters:** WORD wPlayerID, BYTE AnimLibLength, char AnimLib[], BYTE AnimNameLength, char AnimName[], float fDelta, float fDelta, bool loop, bool lockx, bool locky, bool freeze, int time

* ### ClearPlayerAnimation - ID: 87
> **Parameters:** WORD wPlayerID

* ### DeathBroadcast - ID: 166
> **Parameters:** WORD wPlayerID

* ### SetPlayerName - ID: 11
> **Parameters:** WORD wPlayerID, BYTE NameLength, char[] Name, BYTE ShowNameUpdate 

* ### SetPlayerPos - ID: 12
> **Parameters:** float x, float y, float z

* ### SetPlayerPosFindZ - ID: 13
> **Parameters:** float x, float y, float z

* ### SetPlayerSkillLevel - ID: 34
> **Parameters:** WORD wPlayerID, DWORD dSkillID, WORD wLevel

* ### SetPlayerSkin - ID: 153
> **Parameters:** WORD wPlayerID, DWORD dSkinID

* ### SetPlayerTime - ID: 29
> **Parameters:** BYTE bHour, BYTE bSecond

* ### SetPlayerSpecialAction - ID: 88
> **Parameters:** BYTE bActionID

* ### SetPlayerWeather - ID: 152
> **Parameters:** BYTE bWeatherID

* ### SetWorldBounds - ID: 17
> **Parameters:** float max_x, float min_x, float max_y, float min_y

* ### SetPlayerVelocity - ID: 90
> **Parameters:** float x, float y, float z

* ### TogglePlayerControllable - ID: 15
> **Parameters:** BYTE moveable

>**Additional Information:** moveable must be 1 to enable and 0 to disable.

* ### TogglePlayerSpectating - ID: 124
> **Parameters:** BYTE spectating

>**Additional Information:** spectating must be 1 to enable and 0 to disable.

* ### ToggleClock - ID: 30
> **Parameters:** BYTE toggle

>**Additional Information:** toggle must be 1 to enable and 0 to disable.

* ### SetPlayerTeam - ID: 69
> **Parameters:** WORD wPlayerID, BYTE bTeamID

* ### PlayerPlaySound - ID: 16
> **Parameters:** DWORD soundid, float x, float y, float z

* ### GivePlayerMoney - ID: 18
> **Parameters:** DWORD dMoney

* ### ResetPlayerMoney - ID: 20
> **Parameters:** There are no parameters, just send this RPC to the player you wish to reset the money.

* ### ResetPlayerWeapons - ID: 21
> **Parameters:** There are no parameters, just send this RPC to the player you wish to reset the weapons.

* ### GivePlayerWeapon - ID: 22
> **Parameters:** DWORD dWeaponID, DWORD dBullets

* ### PlayAudioStream - ID: 41
> **Parameters:** BYTE UrlLength, char[] Url, float x, float y, float z, float radius, BYTE UsePos

>**Additional Information:** BYTE UsePos must be 1 if you want the sound to play at the position it was set, otherwise send it as 0.

* ### RemoveBuilding - ID: 43
> **Parameters:** DWORD dObjectModel, float x, float y, float z, float radius

* ### SetPlayerHealth - ID: 14
> **Parameters:** float health

* ### SetPlayerArmour - ID: 66
> **Parameters:** float armour

* ### SetPlayerAmmo - ID: 145
> **Parameters:** BYTE bWeaponID, WORD wAmmo

* ### SetPlayerCameraBehindPlayer - ID: 162
> **Parameters:** There are no parameters, just send this RPC to the player you wish to set the camera behind.

* ### SetArmedWeapon - ID: 67
> **Parameters:** DWORD dWeaponID

* ### WorldPlayerAdd - ID: 32
> **Parameters:** WORD wPlayerID, uint8 team, DWORD dSkinId, float PosX, float PosY, float PosZ, float facing_angle, DWORD player_color, uint8 fighting_style

* ### WorldPlayerRemove - ID: 163
> **Parameters:** WORD wPlayerID

* ### CreateExplosion - ID: 79
> **Parameters:** float X, float Y, float Z, int type, float radius

* ### SendDeathMessage - ID: 55
> **Parameters:** WORD wKillerID, WORD wPlayerID, BYTE reason

* ### SendClientMessage - ID: 93
> **Parameters:** DWORD dColor, DWORD dMessageLength, char[] Message

* ### SetPlayerDrunkLevel - ID: 35
> **Parameters:** DWORD dDrunkLevel

* ### SetPlayerFightingStyle - ID: 89
> **Parameters:** WORD wPlayerID, BYTE fightstyle

* ### SetPlayerInterior - ID: 157
> **Parameters:** BYTE bInteriorID

* ### SetPlayerColor - ID: 72
> **Parameters:** WORD wPlayerID, DWORD dColor

* ### ForceClassSelection - ID: 74
> **Parameters:** WORD wPlayerID

* ### ToggleWidescreen - ID: 111
> **Parameters:** bool enable

* ### SetPlayerWantedLevel - ID: 133
> **Parameters:** BYTE bWantedLevel

* ### SetPlayerCameraPos - ID: 157
> **Parameters:** float lookposX, float lookposY, float lookposZ

* ### SetPlayerCameraLookAt - ID: 158
> **Parameters:** float lookposX, float lookposY, float lookposZ, BYTE cutType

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
> **Parameters:** WORD wTextDrawID, BYTE byteFlags, float fLetterWidth, float fLetterHeight, DWORD dwLetterColor, float fLineWidth, float fLineHeight, DWORD dwBoxColor, BYTE byteShadow, BYTE byteOutline, DWORD dwBackgroundColor, BYTE byteStyle, BYTE byteSelectable, float fX, float fY, WORD wModelID, float fRotX, float fRotY, float fRotZ, float fZoom, WORD wColor1, WORD wColor2, char szText[1024]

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
> **Parameters:** INT16 wVehicleID, INT32 ModelID, float X, float Y, float Z, float Angle, INT8 InteriorColor1, INT8 InteriorColor2, float Health, INT8 interior, INT32 DoorDamageStatus, INT32 PanelDamageStatus, INT8 LightDamageStatus, INT8 tireDamageStatus, INT8 addsiren, INT8 modslot0, INT8 modslot1, INT8 modslot2, INT8 modslot3, INT8 modslot4, INT8 modslot5, INT8 modslot6, INT8 modslot7, INT8 modslot8, INT8 modslot9, INT8 modslot10, INT8 modslot11, INT8 modslot12, INT8 modslot13, INT8 PaintJob, INT32 BodyColor1, INT32 BodyColor2

* ### WorldVehicleRemove - ID: 165
> **Parameters:** WORD wVehicleID

## 3D Text Labels

* ### Update3DTextLabel - ID: 58
> **Parameters:** WORD wLabelID

# Incoming RPCs

## EnterVehicle - 26
> **Parameters:** WORD wVehicleID, BYTE bSeat

## ExitVehicle - 154
> **Parameters:** WORD wVehicleID

## SendSpawn - 52
> **Parameters:** No parameters.

## SendChatMessage - 101
> **Parameters:** DWORD length, char[] ChatMessage

## InteriorChangeNotification - 118
> **Parameters:** BYTE bInteriorID

## SendDeathNotification - 53
> **Parameters:** BYTE bReason, WORD wKillerID

## SendCommand - 50
> **Parameters:** DWORD length, char[] commandtext

## SendDialogResponse - 62
> **Parameters:** WORD wDialogID, BYTE bResponse, WORD wListItem, BYTE bTextLength, char[] Text

## ClientCheckResponse - 103
> **Parameters:** BYTE type, DWORD arg, BYTE response

## GiveTakeDamage - 115
> **Parameters:** bool bGiveOrTake, WORD wPlayerID, float damage_amount, DWORD dWeaponID, int bodypart

>**Additional Information:** if bGiveOrTake is false, wPlayerID will receive the damage. If bGiveOrTake is true, wPlayerID will send the damage.

## ClickMap - 119
> **Parameters:** float X, float Y, float Z

## RequestClass - 128
> **Parameters:** WORD wClassID

## RequestSpawn - 129
> **Parameters:** No parameters.

## OnPlayerPickupPickup - 131
> **Parameters:** DWORD dPickupID

## UpdateScoresAndPings - 155
> **Parameters:** No parameters.
