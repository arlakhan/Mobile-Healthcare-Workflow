| Workflow ID | Workflow Name                   | No. of Tasks | Description                                                                     | Key Characteristics                                    |
| ----------- | ------------------------------- | ------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------ |
| W1          | Heart Rate Monitoring           | 100          | Continuous acquisition and analysis of heart rate signals from wearable sensors | Low latency, periodic sensing, anomaly detection       |
| W2          | Medication Adherence Monitoring | 100          | Tracks medication intake, reminders, verification, and compliance reporting     | Event-driven tasks, feedback loops, notifications      |
| W3          | Diet & Nutrition Tracking       | 100          | Records food intake, analyzes nutrients, generates dietary recommendations      | Data aggregation, analytics, user input processing     |
| W4          | Fall Detection & Prevention     | 100          | Uses motion sensors to detect falls and trigger emergency responses             | Real-time processing, sensor fusion, alert system      |
| W5          | Comprehensive Health Monitoring | 100          | Integrates multiple physiological streams for holistic patient monitoring       | High complexity, multi-modal analytics, long pipelines |
v1, v2, v3, … , v100
| Column      | Meaning                                  |
| ----------- | ---------------------------------------- |
| Workflow_ID | Identifier of workflow (W1–W5)           |
| Task_ID     | Task number (1–100)                      |
| Node_Label  | Task label (v1…v100)                     |
| ES          | Assigned edge server                     |
| R_i         | Resource set of server                   |
| C_m_es      | Transmission rate to edge                |
| T_m_off     | Offloading delay                         |
| E_m_off     | Offloading energy                        |
| T_m_exe     | Execution delay                          |
| E_m         | Total energy consumption                 |
| Deadline_OK | Whether deadline constraint is satisfied |
| Score       | Overall performance metric               |
The dataset represents five distinct healthcare application workflows, each comprising 100 interdependent tasks modeled as nodes. These workflows simulate realistic Internet-of-Medical-Things (IoMT) applications executed across local devices and edge computing infrastructure. Each task contains communication, computation, energy, and constraint attributes derived from typical mobile-edge healthcare scenarios. Simpler workflows such as heart rate monitoring emphasize periodic sensing and low latency, while more complex workflows such as comprehensive health monitoring involve multi-modal data fusion, predictive analytics, and large computational pipelines. The dataset is designed to support research in task offloading, scheduling, resource allocation, multi-objective optimization, and performance evaluation of distributed healthcare systems.
