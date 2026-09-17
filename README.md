# real2sim2real

real2sim2real turns human motion-capture demonstrations into bimanual dexterous robot behavior. The pipeline refines MANO replays with physics to recover contact and force information, anchors those contacts while retargeting to DexHand in simulation, then uses residual policy learning for real bimanual robot execution.

## From demonstration to execution

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/human-mocap.gif" alt="Human motion capture of mayonnaise-bottle stacking" width="100%"/><br/><sub><b>1. Human mocap</b> — bimanual bottle stacking</sub></td>
    <td width="50%" align="center"><img src="assets/mano-physics-replay.gif" alt="MANO physics replay of mayonnaise-bottle stacking" width="100%"/><br/><sub><b>2. MANO physics replay</b> — contact-aware refinement</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="assets/dexhand-simulation.gif" alt="DexHand retargeting in simulation for mayonnaise-bottle stacking" width="100%"/><br/><sub><b>3. DexHand in simulation</b> — contact-anchored retargeting</sub></td>
    <td width="50%" align="center"><img src="assets/real-bimanual-execution.gif" alt="Real DexHand bimanual robot executing mayonnaise-bottle stacking" width="100%"/><br/><sub><b>4. Real bimanual execution</b> — DexHand robot deployment</sub></td>
  </tr>
</table>

**Simulation data augmentation**

<img src="assets/simulation-data-augmentation.gif" alt="Diverse simulated trajectories for data augmentation" width="360"/>

Code release coming soon.
