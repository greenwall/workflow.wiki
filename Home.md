## Background

Dompap was initially created as part of a project involving calling several slow and unstable services, in order to deliver documents to users and waiting for the user feedback to call other services. 
Given the poor quality of services involved it was necessary to have a retry mechanism that would pick up even after hours of downtime. 
Ensuring exactly once delivery to users is implemented by check-pointing the state of workflows to resume from last failure.
Being able to provide and overview of the total progress across many users was also required.

## Features

* Keeping logic related to a specific process or workflow in a single Java class (that may delegate) is preferable to distributing parts of the same logic in separate message receivers. 
* Overview of all processes and state is readily available as opposed to a message based implementation which would keep state in messages on queues.
* Fine-grained control over throttling callouts to services.
