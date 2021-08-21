The Issue Order Algorithm consists of the below modules:

### OpenRA.Game\Game.cs

| Function Name | Function Description |
|---|---|
| NetTickScale | Variable that appears to determine on which tick the net packets are sent/received. Should be set as low as possible (ideally 1) |


### OpenRA.Game\Orders\UnitOrderGenerator.cs

| Function Name | Function Description |
|---|---|
| GetCursor() | Function used for determining which cursor to show to the player |
| OrderForUnit() | Function for retrieving the list of orders available upon a right click with the current modifiers (Ctrl, Shift, Alt). Returns the orders in a UnitOrderResult object that is used by Order() to issue the correct order. |
| Order() | Selects the target and actor to create an order for, then uses OrderForUnit to find the appropriate order. Creates and returns the resulting order |
| TargetForInput() | Used to generate the Target that will be assigned to a given order |

### OpenRA.Mods.Common\Orders\UnitOrders.cs

| Function Name | Function Description |
|---|---|
| ProcessOrder() | The main order processing function, via the 'default' case which calls the "ResolveOrder" function |
| ResolveOrder() | Validates the subject and order is valid, then calls ResolveOrder() on the initiating Actor |

### OpenRA.Game\Network\OrderManager.cs

| Function Name | Function Description |
|---|---|
| TryTick() | The main tick function, which decides when orders are to be sent |
| SendOrders() | Sends orders for processing |
| ProcessOrders() | Processes orders that have been sent |

### OpenRA.Game\Orders\WorldInteractionControllerWidget.cs

| Function Name | Function Description |
|---|---|
| ApplyOrders() | Called by HandleMouseInput(). Generates an order, and loops through each order generated, calling IssueOrder(). |
| IssueOrder() | Calls the order generator for each given order. |

### OpenRA.Mods.Common\Orders\Actor.cs

| Function Name | Function Description |
|---|---|
| ProcessOrder() | The main order processing function for actors. Uses resolveOrders, which is an array of resolveOrdersList, which contains a list of all traits that are of type IResolveOrder, that exist upon the class being instantiated |
| QueueActivity() | Called by IResolveOrder.ResolveOrder within the Mobile trait (Mobile.cs). Either sets the CurrentActivity to the order being issued, or queues it up if CurrentActivity is occupied. |
| Tick() | Runs the currentActivity (see IResolveOrder.ResolveOrder() from the Mobile.cs table). |

### OpenRA.Mods.Common\Orders\Mobile.cs
| Function Name | Function Description |
|---|---|
| IResolveOrder.ResolveOrder() | Part of the IResolveOrder interface (as Mobile is a trait of type IResolveOrder). Queues a move via the QueueActivity function within the Actor class (Actor.cs). Setting the currentActivity enables moving to occur within the Tick() of the Actor (represents a single game tick). |
| SetLocation() | Sets the new location and updates the conditions for the unit, based on what conditions it adopts or loses in the new cell (e.g. movement penalty on rough terrain). This is done via the CustomLayerChange() function in OpenRA.Mods.Common\Traits\Conditions\GrantConditionOnLayer.cs |
| SetCenterPosition() | Calls on the Worlds' UpdateMaps() function, which updates both the ScreenMap and ActorMap with the new position details. |


### OpenRA.Mods.Common\Orders\ActivityUtils.cs
| Function Name | Function Description |
|---|---|
| RunActivity() | Part of the IResolveOrder interface (as Mobile is a trait of type IResolveOrder). Queues a move via the QueueActivity function within the Actor class (Actor.cs). Setting the currentActivity enables moving to occur within the Tick() of the Actor (represents a single game tick). |

### OpenRA.Mods.Common\Traits\Move.cs
| Function Name | Function Description |
|---|---|
| OnFirstRun() | Called by the game tick function Tick() within the ActivityUtils.cs module. OnFirstRun() as a general function is the first executable action to be taken upon a command becoming live in the game. For the Move command specificially, it locates the nearest movable cell and checks whether the cell is enterable. |
| EvalPath() | Calls getPath(), which runs a PathSearch from the unit to a given cell or unit. The precise implementation of getPath() depends on the Move being issued, and is created upon the creation of the Move() class |
| Tick() | Runs once at the start of the move to initiate QueueChild(new MoveFirstHalf(..)) function, which instantiates MovePart, the part which moves the unit. |

### OpenRA.Mods.Common\Traits\Move.cs - MovePart abstract class
| Function Name | Function Description |
|---|---|
| MovePart | The constructor for this class sets the facing and rotational angle of the Actor, in preparation for movement. |
| MoveFirstHalf : MovePart | The first half of the movement, called by QueueChild() in the Tick() function of the Move class. |
| MoveSecondHalf : MovePart | The second half of the movement, called by the OnComplete() function of the MoveFirstHalf class. |
| Tick() | The bulk of the MovePart function, this tick corresponds to a game tick, and moves the Actor/unit by calling the SetCenterPosition() function in Mobile.cs. |

### OpenRA.Mods.Common\Orders\OrderGenerator.cs
### OpenRA.Mods.Common\Traits\AttackMove.cs
