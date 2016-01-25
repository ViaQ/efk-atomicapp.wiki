The **bolded** words are the ViaQ components, and inside the parentheses are the working sub-components of the ViaQ component.

The **rsyslog-collector** component listens for syslog messages on UDP port 5141 (by default), formats the messages into the ViaQ JSON format.  The rsyslog output module omamqp1 uses qpid proton to write the message to the **qpid-router** message queue component.

The **fluentd** component uses the im_amqp_qpid input module which uses qpid proton and pulls the messages off of the **qpid-router** message queue component.  This passes the JSON formatted messages to the om_elasticsearch fluentd output module, then into **elasticsearch**.

The **kibana** component can be used to visualize the data in **elasticsearch**.

**rsyslog-collector** (syslog listener - udp port 5141 -> template ViaQ JSON -> omamqp1) -> **qpid-router** -> **fluentd** (im_amqp_qpid -> JSON -> om_elasticsearch) -> **elasticsearch** -> **kibana**
