The **bolded** words are the bitscout components, and inside the parentheses are the working sub-components of the bitscout component.

The **rsyslog-collector** component listens for syslog messages on UDP port 5141 (by default), formats the messages into the BitScout JSON format.  The rsyslog output module omprog is used to exec the omamqp1.py script which uses qpid proton to write the message to the **qpid-router** message queue component.

The **fluentd** component uses the im_exec input module to run the simple_recv.py script that uses qpid proton and pulls the messages off of the **qpid-router** message queue component.  This passes the JSON formatted messages to the om_elasticsearch fluentd output module, then into **elasticsearch**.

The **kibana** component can be used to visualize the data in **elasticsearch**.

**rsyslog-collector** (syslog listener - udp port 5141 -> template bitscout JSON -> om_prog -> omamqp1.py) -> **qpid-router** -> **fluentd** (simple_recv.py -> im_exec -> JSON -> om_elasticsearch) -> **elasticsearch** -> **kibana**
