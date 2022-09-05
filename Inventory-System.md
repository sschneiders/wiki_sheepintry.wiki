## WBP_StorageDisplay
- Displays Multiple *WBP_StorageSlot*s.
- Binds functions to interaction events like *Drop One*, *Drop All*.
## WBP_StorageSlot
- Displays one slot.
- Has event dispatchers for possible slot interactions like *Drop One*, *Drop All*.
## BP_EquipmentComponent
- Calls *WBP_StorageSlot* events on the currently hovered *WBP_StorageSlot* based on user input(InputActions).
