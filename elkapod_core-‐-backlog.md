### General 
1. Check all QOS profiles in elkapod_core nodes and controllers and adjust them to the requirements.
2. Fix pitch and roll demo nodes (after execution is completed the node does not shutdown).
3. Maybe change type of some interfaces for elkapod_gait_generator (to be reconsidered).
4. Separate configs for real robot PID and simulation robot PID (and this time passing the config correctly).
5. Use gamepad feedback when changing states in motion manager (enabled by parameter)

### System tests
1. Gait generator RT loop execution measurements -> to be included in the thesis


