SGA2-C10.4.4.3 NRP Robot Designer

Target milestones are expressed in months starting from the SGA2 start (e.g. First month = **m1**, etc.).

1. Implementation of the "NRP Robot Designer" component

    1.1. Implementation of an interactive layout (**m6**)

    The "NRP Robot Designer" component is composed of several sub-components embedded in an online web page.
    The layout of the "NRP Robot Designer" component should rely on a front-end framework such as `Bootstrap` to help position and to move the embedded components.
    The layout should be intuitive and user-friendly, with quick access to all the features.

    1.2. Implementation of the 3D View component (**m12**)

    The 3D View component displays a 3D representation of the current state of the robot model.
    This component should be able to display robot parts as close as possible of the final representation used in "NRP Simulator".
    The same rendering technology based on `ThreeJS` should be used in both the "NRP Robot Designer" and in "NRP Simulator".

    1.3. Implementation of the Robot Part Browser component (**m16**)

    The Robot Part Browser component allows the user to browse, select and add a robot part (body, actuator, sensor, passive parts, etc.) to the scene.
    Finding a robot part should be facilitated by the use of folders and searching features.

    1.4. Implementation of the interaction tools (**m16**)

    The interactions with the "NRP Robot Designer" component may change depending on the status of a dedicated menu.
    Basically, interactions are:

        - To move the robot parts.
        - To move the viewpoint.
        - To select and to add a robot part, and (optionally) snap it to an existing robot part.

    These interactions may depend on some parameters such as a snap grid.
    Interactions involve also keyboard shortcuts.
    Interactions also includes also copy-paste, delete, undo/redo, multiple selection and groups mechanisms.

    1.5. Implementation of the Robot Part Editor component (**m16**)

    The Node Editor component is used to change the parameters of a part.
    Typical parameters are the size of robot part, its color, etc.

    1.6. Implementation of the robot model format (**m16**)

    The robot's model is stored as an XML file.
    Some menu allows to download or upload this file.

    1.7. Implementation of the snap mechanism (**m18**)

    The snap mechanism is present in this design to facilitate attaching robot parts together without requiring very fine placement.
    The parent robot part contains data about snapping, such as the type of connections allowed or geometric constraints, following a socket and slot mechanism.

2. Validation on robotics kits

    The "NRP Robot Designer" component will be validated on several real-world robotics kits, including:

    - the "TinkerBots - Sensoric Mega Set" robotics kit (**m18**)
    - the "makeblock - mBot" robotics kit (**m23**)

    The aim is to be able to create easily the demonstration setup of these kits using the "NRP Robot Designer".

3. Documentation (**m24**)

    The documentation consists in:

    - A documentation for the "NRP Robot Designer" targeting users is implemented and accessible from the "NRP Robot Designer" itself.
    - A technical documentation for the "NRP Robot Designer".
    - A technical documentation for the XML format describing a robot model, and an example about how to convert it to a robotics simulator.
