## Objects

<dl>
<dt><a href="#area">area</a> ⇒</dt>
<dd><p>Library that deals with areas.</p>
</dd>
<dt><a href="#room">room</a> ⇒</dt>
<dd><p>Library that deals with rooms.</p>
</dd>
<dt><a href="#util">util</a> ⇒</dt>
<dd><p>Simple Code Utility library.
&quot;Code&quot;s are the identifier codes the game uses to store data in the database.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#MUDLib">MUDLib(client)</a> ⇒</dt>
<dd><p>A library for interfacing with the RedMUD&#39;s Redis backend.</p>
</dd>
</dl>

<a name="area"></a>

## area ⇒
Library that deals with areas.

**Kind**: global namespace  
**Returns**: An access object.  

| Param | Type | Description |
| --- | --- | --- |
| client | <code>any</code> | A redis client object. |


* [area](#area) ⇒
    * [.setArea(areaCode, areaData)](#area.setArea) ⇒ <code>boolean</code>
    * [.getAreas(callback)](#area.getAreas)
    * [.getArea(areaCode, callback)](#area.getArea)
    * [.deleteArea(areaCode)](#area.deleteArea)

<a name="area.setArea"></a>

### area.setArea(areaCode, areaData) ⇒ <code>boolean</code>
Set an area. See documentation for area-object structure.areaData.areacode must match areaCode unless you are updating the areaCodestructure. Then it can be omitted.Example Area Structure:{    areacode: "KDV",    name: "Kobold Valley",    description: "A valley filled with dangerous Kobolds.",    size: 0}

**Kind**: static method of <code>[area](#area)</code>  
**Returns**: <code>boolean</code> - False if the set failed.  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The area code to set. |
| areaData | <code>any</code> | The area data. |

<a name="area.getAreas"></a>

### area.getAreas(callback)
Get the areas.Callback signature is function(areas) where areas is an array of area codes.

**Kind**: static method of <code>[area](#area)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>any</code> | The callback to feed the areas to. |

<a name="area.getArea"></a>

### area.getArea(areaCode, callback)
Get an area.Callback signature is function(area) where area is an area's data.Area data signature can be found in the documentation.

**Kind**: static method of <code>[area](#area)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The areacode to fetch. |
| callback | <code>any</code> | The callback to execute. |

<a name="area.deleteArea"></a>

### area.deleteArea(areaCode)
Delete an area.

**Kind**: static method of <code>[area](#area)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The areacode to delete. |

<a name="room"></a>

## room ⇒
Library that deals with rooms.

**Kind**: global namespace  
**Returns**: A function access object.  

| Param | Type | Description |
| --- | --- | --- |
| client | <code>any</code> | A redis client. |


* [room](#room) ⇒
    * [.addRoom(areaCode, roomData, callback)](#room.addRoom)
    * [.reserveRoomNumber(areaCode, callback)](#room.reserveRoomNumber)
    * [.getRoomCode(roomData)](#room.getRoomCode) ⇒
    * [.setConnection(command, sourceRoom, destinationRoom, callback)](#room.setConnection)
    * [.setRoom(areaCode, roomNumber, roomData)](#room.setRoom)
    * [.connectRooms(roomA, roomB, callback)](#room.connectRooms)
    * [.getRoom(areaCode, roomNumber, callback)](#room.getRoom)
    * [.deleteRoom(areaCode, roomNumber, callback)](#room.deleteRoom)

<a name="room.addRoom"></a>

### room.addRoom(areaCode, roomData, callback)
Add a room to an area.The callback signature is function(roomNumber).This function validates the area code, verifies area existence, automatically increments the area size, and defines the room number.The room data structure can be found in the documentation.Example Room Data:{     areacode: koboldValleyArea.areacode,     roomnumber: 1,     name: 'Western Overlook',     description: 'A short cliff overlooks a small, fertile valley. You can see scores of Kobolds milling about doing whatever it is Kobolds do.'}

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The area code. |
| roomData | <code>any</code> | The room's data. This structure is defined in the documentation. |
| callback | <code>any</code> | Optional callback. |

<a name="room.reserveRoomNumber"></a>

### room.reserveRoomNumber(areaCode, callback)
Reserve a room number.The callback signature is function(roomNumber).

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The area code. |
| callback | <code>any</code> | The optional callback. |

<a name="room.getRoomCode"></a>

### room.getRoomCode(roomData) ⇒
Internal function used to turn room data objects into room keys whileautomatically filtering out room codes.This function is private and primarily used for the addConnection and connectRooms funcitons.

**Kind**: static method of <code>[room](#room)</code>  
**Returns**: A room code.  

| Param | Type | Description |
| --- | --- | --- |
| roomData | <code>string</code> &#124; <code>object</code> | The room data to turn into a code. Will also take a code as a string. |

<a name="room.setConnection"></a>

### room.setConnection(command, sourceRoom, destinationRoom, callback)
Set the connection for a source room through the provided command to the destination room.The callback should have the following signature: function(). Yes, it's empty, and entirely optional.

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| command | <code>any</code> | The transversal command. |
| sourceRoom | <code>any</code> | The room to add the exit to. |
| destinationRoom | <code>any</code> | The room to connect the source room to. |
| callback | <code>any</code> | An optional callback. |

<a name="room.setRoom"></a>

### room.setRoom(areaCode, roomNumber, roomData)
Set a room's data.The callback's signature is function() (yes, it's empty).Example Room Data:{     areacode: koboldValleyArea.areacode,     roomnumber: 1,     name: 'Western Overlook',     description: 'A short cliff overlooks a small, fertile valley. You can see scores of Kobolds milling about doing whatever it is Kobolds do.'}

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type |
| --- | --- |
| areaCode | <code>any</code> | 
| roomNumber | <code>any</code> | 
| roomData | <code>any</code> | 

<a name="room.connectRooms"></a>

### room.connectRooms(roomA, roomB, callback)
Connect roomA to roomB with the provided roomA.command,and connect roomB to roomA with the provided roomB.command.Callback function signature is function(). Yes, it's empty, and totally optional.Connection signatures are objects with the following structure:{ source: object|string, command: string }The source member is either a room data object, or a room code string.Room data objects are defined in the documentation.

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| roomA | <code>any</code> | Connection signature for roomA. |
| roomB | <code>any</code> | Connection signature for roomB. |
| callback | <code>any</code> | Optional blank callback. |

<a name="room.getRoom"></a>

### room.getRoom(areaCode, roomNumber, callback)
Get a room by area code and room number.Callback signature is function(roomdata).

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The room area. |
| roomNumber | <code>any</code> | The room number. |
| callback | <code>any</code> | The roomdata callback. |

<a name="room.deleteRoom"></a>

### room.deleteRoom(areaCode, roomNumber, callback)
Delete a room from an area.If the deleted room was the last room in the area, delete the area.The callback function has the following signature: function(status)where status is an object with the following structure:{     msg: string,     code: number}If a single room was deleted but the area was not, the status code will be 1, and msg will be blank.If the area was deleted, the status code will be 101 and the message will explain that the area was deleted.

**Kind**: static method of <code>[room](#room)</code>  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The area code. |
| roomNumber | <code>any</code> | The room number. |
| callback | <code>any</code> | Optional callback. |

<a name="util"></a>

## util ⇒
Simple Code Utility library."Code"s are the identifier codes the game uses to store data in the database.

**Kind**: global namespace  
**Returns**: An access object.  

* [util](#util) ⇒
    * [.BuildCode(Passed)](#util.BuildCode) ⇒
    * [.BuildAreaCode(areaCode)](#util.BuildAreaCode) ⇒
    * [.BuildRoomCode(areaCode, roomNumber)](#util.BuildRoomCode) ⇒
    * [.BuildRoomExitsCode(areaCode, roomNumber)](#util.BuildRoomExitsCode) ⇒
    * [.ConvertRoomToExitsCode(roomCode)](#util.ConvertRoomToExitsCode) ⇒
    * [.ExtractAreaCode(areaCode)](#util.ExtractAreaCode) ⇒

<a name="util.BuildCode"></a>

### util.BuildCode(Passed) ⇒
Base code building function. Other functions call this.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: Joins all argument values with colons.  

| Param | Type | Description |
| --- | --- | --- |
| Passed | <code>arguments:any</code> | arguments must be castable to string through a toString() function. |

<a name="util.BuildAreaCode"></a>

### util.BuildAreaCode(areaCode) ⇒
Builds an area code.Area codes are prefaced with the AREAS: key.If the passed area code already begins with AREAS:, no further building will occur.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: A fully-formatted area code.  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The code to append to AREAS: |

<a name="util.BuildRoomCode"></a>

### util.BuildRoomCode(areaCode, roomNumber) ⇒
Builds a room code.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: A fully-formed room code.  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The room's area. |
| roomNumber | <code>number</code> | The room's number. |

<a name="util.BuildRoomExitsCode"></a>

### util.BuildRoomExitsCode(areaCode, roomNumber) ⇒
Builds a room exits code.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: A fully-formed room exits code.  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The room's area. |
| roomNumber | <code>number</code> | The room's number. |

<a name="util.ConvertRoomToExitsCode"></a>

### util.ConvertRoomToExitsCode(roomCode) ⇒
Converts a room code to a room exits code.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: A fully formed room exits code.  

| Param | Type | Description |
| --- | --- | --- |
| roomCode | <code>any</code> | Any fully formed room code. |

<a name="util.ExtractAreaCode"></a>

### util.ExtractAreaCode(areaCode) ⇒
Extract an area code from a fully formed area code.

**Kind**: static method of <code>[util](#util)</code>  
**Returns**: The extracted area code.  

| Param | Type | Description |
| --- | --- | --- |
| areaCode | <code>any</code> | The area code to extract from. |

<a name="MUDLib"></a>

## MUDLib(client) ⇒
A library for interfacing with the RedMUD's Redis backend.

**Kind**: global function  
**Returns**: A function-access object.  

| Param | Type | Description |
| --- | --- | --- |
| client | <code>any</code> | The client object used by the library instance. |

