Inputs for the SCOG travel demand model include network objects and socioeconomic/land use data. The 'Base' version of the model system can be accessed by navigating to the 'Basic settings' tab and clicking 'Edit base version' in the scenario manager window. Changes to the 'Base' version will carry through to all future scenarios, so adjustments should be made with care.

### Network Objects

### Polygons

#### Zones

Zones contain the socioeconomic and land-use data used in trip generation. When a new zone is created, new Connectors must be drawn to carry traffic into and out of the zone, specifically to and from the zone centroid (which will be created with the new zone). The following attributes are user inputs, and must be manually input when creating a new zone.

Attribute | Description
-- | --
No | Zone number
ACS_AvgHHSize | Average HH Size from ACS Tract
ACS_AvgHHSize_BG | Average HH Size from ACS Block Groups
HOUSINGUNITSS | Number of households based on census data
HHINC | Household Income
HHPOP | Household Population
HHSIZE | Average Household Size
Emp_Education | Education sector Employment
Emp_FIRES | Finance, Insurance, and Real Estate Services Employment
Emp_Government | Government Employment
Emp_Health | Health Employment
Emp_Mfg | Manufacturing Employment
Emp_Resource | Resource (Agriculture and Mining) Employment
Emp_Retail | Retail Employment
Emp_WTCU | Warehouse, Transportation, Communications, Utilities Employment
Emp_Self | Other Employment
TotEmployment | Total Employment
TotPopulation | Total Population
EXT_AUTO_GROWTH | Annual growth rate of external auto trips (imported from External Station Summary input)

### Roadway Network

#### Nodes

Nodes define the breaks between Links in the roadway network. The following attributes are user inputs, and must be manually input when creating a new node.

Attribute | Description
-- | --

ControlType | Control type

#### Links

Links are the roadways that carry traffic in the network. The following attributes are user inputs, and must be manually input when creating a new link.

Attribute | Description
-- | --
Name | Name of roadway
NumLanes | Number of lanes
TSysSet | Transport systems allowed on the link
TypeNo | Link Type
V0PrT | Free-flow speed of private transport (cars and trucks)


#### Turns

Turns define the connection between links across a node. A new turn will automatically be created when a link is added or split, and the following attributes can be edited by the user for customization purposes. They will default to specific values if the user does not touch them.

Attribute | Description
-- | --
TypeNo** | Turn Type
TSysSet*** | Transport systems allowed to use the turn

**Defaults to 1 = right, 2 = straight, 3 = left, 4 = U-turn based on turn geometry. Can also be set to 6 to simulate a Ramp Meter. This works by adjusting the Volume-Delay function used at that turn to add delay and simulate a ramp meter.

***Defaults to include transport systems allowed on the inbound and outbound link. Can be adjusted to (for example) disallow cars from making a left turn, but allow transit, bikes, and pedestrians to do so.

#### Connectors

Connectors function like links, but they are specifically for carrying traffic between the link roadway network and zones. Specifically, connectors attach on either end to a zone centroid and a nearby node. They are intended to represent the average pathway into and out of a zone. This negates the need for excessive and computationally expensive local roadways as part of the link network. Drawing new connectors is a requirement when adding a new zone. 

### Validation

#### Screenlines

Screenlines are used to define break points in the model network to understand traffic flow between regions. 

#### Count Locations

Count Locations are added as Visum POIs and tied to individual Links by No (ID) in the count database CSV file.
