## General Architecture

The project is hosted on GCP (Google Cloud Platform).

The UI is served as a single-page application by the same web server that provides the API to the backend's functionality. This was a decision in favor of operational simplicity. A different option would have been to deploy the frontend and backend separately, but given the sporadic usage that can be expected from an assessment scheduling service, the additional flexibility gained by such a setup would not have justified the added complexity.

The cloud architecture contains a managed PostgreSQL database instance and a cloud storage bucket for static- and media files. The service is built via a CloudBuild service account, the service container is then run by a CloudRun service account. 

The cloud architecture is defined using Terraform code. This allows developers to spin up the whole infrastructure in a controlled procedure without depending on the volatile Google Cloud UI. When changes to the `terraform` branch are pushed to GitHub, a revision on a [remote state management system](https://app.terraform.io/app/) with a secrets vault is triggered. This service directly communicates with GCP and orders the required changes.

The scheduling algorithms are implemented within a proper Python package, which is integrated into the Django web server. Since the scheduling process is highly specific for CODE University, publishing a decoupled library seemed like an unjustified effort.

![architecture](https://user-images.githubusercontent.com/55152414/172692932-60553658-2d61-4309-b3d4-04f81704ee87.jpg)

## Backend

The Django backend contains various apps that each provide request handlers (so-called 'views'), models (which correspond to database tables), serializers (which are in charge of data serialization and de-serialization for HTTP communication), and admin specifications (such that the app's resources can be accessed via the Django admin UI). Consider the following overview:

| App name  | Function |
| ------------- | ------------- |
| `user`  | User and organization management (resources are linked to organizations rather than users because EO staff may change)  |
| `staff`  | Data and functionality related to assessors and helpers  |
| `exam`  | Models directly related to exam data, such as exams, modules, and students  |
| `schedule`  | Organization and processing of assessment schedules and their normalized database representations (e.g., exam blocks, slots, windows)  |
| `core`  | Core functionality not directly related to the specific business logic of this project  |

