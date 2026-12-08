# Putting it together

This is the whole of the Shipping context's voyage.croft file, in one piece. Each part has its own chapter; here you can see how they sit together.

The file uses three things declared in other files of the same context: the `Loaded` [constraint](09-constraints.md), and the `step` and `navigable` [functions](19-functions.md). A context can be split across files, and the compiler joins the parts before checking them.

```croft
// A ship on one voyage, and the containers it carries.
context Shipping {
    import { max } from Std.Numbers

    export {
        VoyageId,
        ContainerId,
        Position,
        Voyage.ContainerEmptied
    }

    const MAX_CONTAINERS: Int = 16
    const MAX_WEIGHT_KG: Int = 30000

    identity VoyageId for Voyage: Int where Range(1, 999)
    identity VesselId for Vessel: Int where Range(1, 99)
    identity ContainerId for Container: Int where Range(0, MAX_CONTAINERS - 1)

    enum Direction { North, East, South, West }

    // Values live at context level and are shared.
    // Where a vessel is, in whole degrees.
    value Position {
        latitude: Int where Range(-90, 90)
        longitude: Int where Range(-180, 180)
    }

    aggregate Voyage {
        id: VoyageId
        vessel: Vessel
        containers: List<Container> where Length(0, MAX_CONTAINERS), each Loaded
        destination: Position

        // Entities live only inside their aggregate.
        entity Vessel {
            id: VesselId
            position: Position
            crew: Int where Range(1, 40)
        }

        entity Container {
            id: ContainerId
            weight_kg: Int where Range(0, MAX_WEIGHT_KG)
        }

        event VesselMoved { to: Position }
        event ContainerUnloaded { container_id: ContainerId  remaining_kg: Int }
        event ContainerEmptied { container_id: ContainerId  at: Position }

        // Moves the vessel one degree, unless the water there can't be sailed.
        command Steer(direction: Direction) = {
            let next = step(vessel.position, direction)
            if navigable(next) {
                set vessel = vessel with { position: next }
                emit VesselMoved { to: next }
            }
        }

        // Unloads part of one container, and takes it off the ship once it's empty.
        command Unload(container_id: ContainerId, weight_kg: Int where Range(1, 5000)) {
            containers.contains(container_id)
        } = {
            let container = containers.get(container_id)
            let remaining_kg = max(0, container.weight_kg - weight_kg)
            emit ContainerUnloaded { container_id, remaining_kg }
            if remaining_kg == 0 {
                set containers = containers.remove(container_id)
                emit ContainerEmptied { container_id, at: vessel.position }
            }
            if remaining_kg > 0 {
                set containers = containers.replace(container with { weight_kg: remaining_kg })
            }
        }
    }
}
```
