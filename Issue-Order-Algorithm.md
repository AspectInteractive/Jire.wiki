The Issue Order Algorithm consists of the below modules:

The Path Finding Algorithm is predominantly composed of the below modules, among others. The below documentation outlines key modules and their responsibilities within the algorithm

### OpenRA.Game\Orders\UnitOrderGenerator.cs

| Function Name | Function Description |
|---|---|
| GetCursor() | Function used for determining which cursor to show to the player |
| OrderForUnit() | Function for retrieving the list of orders available upon a right click with the current modifiers (Ctrl, Shift, Alt). Returns the orders in a UnitOrderResult object that is used by Order() to issue the correct order. |
| Order() | Selects the target and actor to create an order for, then uses OrderForUnit to find the appropriate order. Creates and returns the resulting order |

### OpenRA.Mods.Common\Orders\UnitOrders.cs

| Function Name | Function Description |
|---|---|
| ProcessOrder() | The main order processing function, via the 'default' case which calls the "ResolveOrder" function |
| ResolveOrder() | Validates the subject and order is valid, then calls ResolveOrder() on the initiating Actor |

### OpenRA.Mods.Common\Orders\Actor.cs

| Function Name | Function Description |
|---|---|
| ProcessOrder() | The main order processing function, via the 'default' case which calls the "ResolveOrder" function |

### OpenRA.Mods.Common\Orders\OrderGenerator.cs
### OpenRA.Mods.Common\Traits\AttackMove.cs
