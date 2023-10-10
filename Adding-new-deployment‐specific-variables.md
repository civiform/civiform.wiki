Sometimes, we'll need to add new variables for use in the deployment system.  Some examples of this are https://github.com/civiform/cloud-deploy-infra/pull/259/files and https://github.com/civiform/cloud-deploy-infra/pull/206/files.  These variables are not passed through to the CiviForm server, but are used for managing cloud resources via Terraform.  To add one:
1. Add the variable to variable_definitions.json in cloud/aws/templates/aws_oidc.  Set at least these fields:
  - required - Denotes if a value must be defined
  - secret - Set it to false. I think this was perhaps intended to denote if a value was a secret to be stored in the secrets manager, but we aren't using it that way right now.  See https://github.com/civiform/cloud-deploy-infra/pull/242/files for adding a secret.
  - tfvar - Set to true if it's a variable to be set in variables.tf used for the deployment system
  - type - The type of variable (e.g. string, bool, enum, integer etc.)
  You may also provide a regex to validate the value against.
2. Add the variable to variables.tf, with a description. Add a default if it isn't a required variable.
3. Use the variable where appropriate in terraform manifests.
