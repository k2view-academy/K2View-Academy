# Entity Reservation

The entity reservation feature has been added in TDM 7.4. This feature provides the user with better control over the tested entities in their environments and **enables the user to reserve (lock) entities on the testing environment and thus to prevent other users from re-provisioning or deleting these entities into/from the testing environment** until the user completes the functional tests and can release these entities.

However, the **user can still load a replica of the reserved entity** using either the [Replace IDs for the copied entities](/articles/TDM/tdm_gui/17a_task_target_component_entities.md#replace-ids-for-the-copied-entities) or the [Generate clones for an entity](/articles/TDM/tdm_gui/17a_task_target_component_entities.md#generate-clones-for-an-entity) option in the TDM task.

The reserved entities are **marked as reserved in the TDM DB**. Note that the reserved entities are **not physically locked** in the target environment. Other users can still update the reserved entities in the target environment.

## **How Can I Reserve Entities?** 

A [TDM Task](/articles/TDM/tdm_gui/14_task_overview.md) can reserve entities in one of two ways:

1. [Load tasks](/articles/TDM/tdm_gui/17a_task_target_component_entities.md#load) - reserve the copied entities on target.
2. [Reserve tasks](/articles/TDM/tdm_gui/17a_task_target_component_entities.md#reserve) - reserve selected entities on the target environment.

In both cases, the **task execution** marks the **root target entity IDs** as reserved. On load and reserve tasks, the task execution reserves each root entity ID before loading it to the target environment. If the *reserve* fails for any reason, the entity is marked as failed and it is not loaded to the target environment.

If the loading of the root entity fails, the [TDM orchestration process](/articles/TDM/tdm_implementation/10_tdm_generic_broadway_flows.md#tdm-entity-orchestration-flows) deletes the failed entity from the TDM DB **tdm_reserved_entities** table.

Note that entities can only be reserved by load or reserve tasks. A 'reservation' of entities by the extract task is implemented by the Data Versioning functionality.

## **Who Can Reserve Entities?** 

- Admin
- Environment Owner
- Tester: 
  - The maximum number of reserved entities by a tester is set per a TDM environment on the TDM environment [permission set](/articles/TDM/tdm_gui/10_environment_roles_tab.md). 
  - A tester must set a retention period on the reserved entity. The maximum number of days of a reservation period is set in the **tdm_general_parameters** TDB DB table in the **MAX_RESERVATION_DAYS_FOR_TESTER** parameter.

The default reservation period is set in the **RESERVATION_DEFAULT_PERIOD_UNIT** and **RESERVATION_DEFAULT_PERIOD_VALUE** parameters (default: 5 days), and the units that users can select for a reservation period are set in the **RESERVATION_PERIOD_TYPES** parameter. These parameters are set in the Retention & Reservation tab of the General Parameters window. Click for more information about the [retention and reservation parameters](/articles/TDM/tdm_configuration/02_tdmdb_general_parameters.md#retention-and-reservation-parameters).

## Task Execution - Entity Reservation Validations

- **Validate the number of reserved entities:**  Accumulate the number of reserved entities that are allowed for the user in the target environment. If the total number of reserved entities exceeds the user's permissions on the environment, return an error. For example, if the user is allowed to reserve up to 70 entities in ST1 and there are 50 entities that are already reserved for the user in ST1, the user can reserve up to additional 20 entities in ST1.

- **Validate the retention period** to verify that the number of days does not exceed the maximum number of days allowed for the tester.

- **Validate the task's entities**:

  - Filter out entities reserved by another user or all reserved entities when running a task, depending on the [filter out reserved entities](/articles/TDM/tdm_gui/15a_entity_subset.md#filter-out-reserved-entities) setting in the task.
  - If an entity is reserved, its execution fails.


## Reserved Entity's Attributes

The reserved entities are kept in a dedicated TDM DB table: **tdm_reserved_entities**. Each entity has its own record.

The key of each reserved entity consists of the combination of the following fields:

- **entity_id** - populated with the **target entity ID**.
- **be_id** - populated with the unique identifier of the task's Business Entity (BE).
- **env_id** - populated with the unique identifier of the task's target environment.

The table contains the following information:

- **Key fields** - entity_id, be_id and env_id.

- **Task identifiers** - task_id and task_execution_id. Identify the task execution that reserved the entities.

- **Reservation period** - start_datetime and end_datetime. Note that admin and environment owner users can reserve entities for an unlimited period. In this case, the end_datetime will be empty.

- **reservation_owner** - the user ID that reserved the entities. 

- **reserve_notes** - a free text concerning the reserved entity.

  

## **Reserved Entities Management**

The [Reserve Entities window](/articles/TDM/tdm_gui/13_reserved_entities_window.md) enables the TDM users to run the following activities on the reserved entities:

- **View**: Each user can view the list of entities, reserved on their environment, in order to avoid running functional tests on entities reserved by other users.

- **Release** reserved entities:
  - Release your entities
  - Environment owner can release all entities in their environment
  - Admin user can release all entities

- **Update** reserved entities:
  - Update the reservation end date
  - Add a note for the reserved entities

## Releasing Reserved Entities

**Explicit release**: Release entities via the **new Reserved Entities window**. The entities are deleted from the reserved entities TDM table.

**Implicit release**: A reserved entity can be released by either one of the following scenarios:
- The reservation period ends. The entity is automatically released and is no longer reserved. The [TDM cleanup process](06_tdmdb_cleanup_process.md) deletes the TDM_RESERVED_ENTITIES records whose END_DATETIME is earlier than the current time. If the entity is reserved again before the record is deleted, the record is updated with the new owner and the new reservation period dates.

- A [delete only task](/articles/TDM/tdm_gui/17a_task_target_component_entities.md#delete) releases the deleted entities and deletes them from the reserved entities TDM table.

  

[![Previous](/articles/images/Previous.png)](07_tdm_parameters_handling.md)
