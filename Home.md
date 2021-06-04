Velkommen til Dataplattform wiki!

## Generell info
* [[Quick start]]
* [Worklog](https://github.com/knowit/Dataplattform-issues/projects/3)
* [Backlog](https://github.com/knowit/Dataplattform-issues/projects/4)
* [System modeller](Arkitektur)
* [Tjenester og sammenhenger](Tjenester og sammenhenger)

### Miljøer
Vi har(Kommer til å få) tre forskjellige miljøer.
* Prod
* (Test)
* Dev

Dev og test skal være på samme AWS-account, mens Prod skal være på en account vi ikke har tilgang til og som blir deployet ved en merge til master på github. Det har ikke vært prioritert å lage et test-miljø, men VPC for produksjonsmiljø er laget og skal være klart for å brukes. 


### Repoer
* [Dataplattform](https://github.com/knowit/Dataplattform)
* [Dataplattform-infrastructure](https://github.com/knowit/DataplattformV2-infrastructure)
* [Dataplattform-Hardware](https://github.com/knowit/Dataplattform-Hardware)
* [Dataplattform-GSuite-Addon](https://github.com/knowit/Dataplattform-GSuite-Addon)
* [Dataplattform-Machine-Learning](https://github.com/knowit/Dataplattform-Machine-Learning)
* [Dataplattform-slack-logs](https://github.com/knowit/Dataplattform-slack-logs)
* [Eventbox-Frontend](https://github.com/knowit/Dataplattform-Eventbooks-Frontend)
* [Eventbox-Backend](https://github.com/knowit/Dataplattform-Eventbooks-Frontend)
* [Knowit Folk](https://github.com/knowit/folk-webapp)


### Nyttige resources
* [Basic aws-resources overview](https://www.youtube.com/watch?v=TkT4iFRkaZk)
* [Serverless doc](https://serverless.com/framework/docs/providers/aws/guide/serverless.yml/)
* [AWS Cloudformation doc](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
* [Hello world for aws-lambda serverless](https://github.com/knowit/Dataplattform-version2/blob/master/templates/lambda/serverless.yml)
* [Boto3 reference documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/index.html)