# Incoming RPCs

## Attached Objects

* ### SetPlayerAttachedObject - ID: 113
> **Parameters:** WORD playerid, int Index, bool create, int Model, int bone, float fOffsetX, float fOffsetY, float fOffsetZ, float fRotX, float fRotY, float fRotZ, float fScaleX, float fScaleY, float fScaleZ, DWORD materialcolor1, DWORD materialcolor2

>**Additional Information:** This RPC can be used to Attach/Remove objects from players. To attach, the 3rd parameter (bool create) must be true. To remove, send the first three parameters only and make sure the 3rd one is false.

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

## Gang Zones

* ### AddGangZone - ID: 108
> **Parameters:** WORD wGangZoneID, float min_x, float min_y, float max_x, float max_y

* ### GangZoneDestroy - ID: 120
> **Parameters:** WORD wGangZoneID

* ### GangZoneFlash - ID: 121
> **Parameters:** WORD wGangZoneID, DWORD color

* ### GangZoneStopFlash - ID: 85
> **Parameters:** WORD wGangZoneID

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

## Name Tags

* ### ShowPlayerNameTag - ID: 80
> **Parameters:** WORD wPlayerID, BYTE show

