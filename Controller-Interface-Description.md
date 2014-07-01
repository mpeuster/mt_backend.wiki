The controller offers a RESTful interface which is available over the internet and over the local network.

This interface can be used by three components:

* **UE --> Controller:** UE registers itself and updates its context (status) e.g. display on/off or stream on/off.
* **Location Service --> Controller:** The 3rd party location service can inject location information of registered UE.
* **GUI <-- Controller:** The GUI can use this interface to pull the current system state e.g. the context of the UEs or the status of the access points.


## User Equipment

### Endpoints
<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><tt>/api/ue</tt></td>
<td>POST</td>
<td>Registers user equipment in the system. Creates the context of the UE which can later be updated by a PUT request. Returns an URL (with ID) to access the context of this UE.</td>
</tr>

<tr>
<td><tt>/api/ue</tt></td>
<td>GET</td>
<td>Returns a list of URLs for all currently registered UE.</td>
</tr>

<tr>
<td><tt>/api/ue/{id}</tt></td>
<td>GET</td>
<td>Returns the complete context (status) of the UE specified by the ID argument.</td>
</tr>

<tr>
<td><tt>/api/ue/{id}</tt></td>
<td>PUT</td>
<td>Updates the context of a already registered UE.</td>
</tr>

<tr>
<td><tt>/api/ue/{id}</tt></td>
<td>DELETE</td>
<td>Removes a UE from the system and deletes its context.</td>
</tr>
</table>


### Messages

## 3rd Party Location Service
We will use a 3rd party location service in the demo. So the location of a UE is not transmitted within context updates of the UEs. To make the integration of the location service easier an additional endpoint for location updates is provided. Each update contains an identifier, which is used to map locations to UEs.

<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><tt>/api/location</tt></td>
<td>POST</td>
<td>Delivers new location data. The location is mapped to the UE which has the same location identifier. If there is no matching UE registered with the system this call will not change anything.</td>
</tr>
</table>

### Messages

## Access Point Status
This interface also provides the current status of the access points which can be used for the demonstration GUI.

<table>
<tr>
<th>Endpoint</th>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td><tt>/api/accesspoints</tt></td>
<td>GET</td>
<td>Returns a list (URLs) of attached access points.</td>
</tr>

<tr>
<td><tt>/api/accesspoints/{id}</tt></td>
<td>GET</td>
<td>Returns the current status of an access point.</td>
</tr>
</table>

### Messages


<!--
<tr>
<td></td>
<td></td>
<td></td>
</tr>
//-->

