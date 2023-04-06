You will need to run the following commands in a logged in AWS terminal session.

You will need to obtain real values for the following (real values not documented publicly, placeholder values shown below):

* SSM jump box instance ID - `i-0ffffffffffffffff`
* API ECS instance IP address - `1.2.3.4`
* RDS instance IP address -  `2.3.4.5`

To port forward the API to your local system (note that you can change the localPortNumber to any port you wish to use locally, this example uses port 7080):

`aws ssm start-session --target i-0ffffffffffffffff --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters host="1.2.3.4",portNumber="80",localPortNumber="7080"`

To port forward the RDS database directly to your local system:

`aws ssm start-session --target i-0ffffffffffffffff --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters host="2.3.4.5",portNumber="5432",localPortNumber="5432"`