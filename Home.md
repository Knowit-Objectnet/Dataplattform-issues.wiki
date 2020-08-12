Velkommen til Dataplattform wiki!

## Generell info
[Worklog](https://github.com/knowit/Dataplattform-issues/projects/3)
[Worklog](https://github.com/knowit/Dataplattform-issues/projects/4)
[System modeller](Arkitektur)

### Miljøer
Vi har(Kommer til å få) tre forskjellige miljøer.
* Prod
* Test
* Dev

Dev og test skal være på samme AWS-account, mens Prod skal være på en account vi ikke har tilgang til og som blir deployet ved en merge til master på github.


### Repoer
* [Dataplattform](https://github.com/knowit/Dataplattform)
* [Dataplattform-infrastructure](https://github.com/knowit/DataplattformV2-infrastructure)
* [Dataplattform-Hardware](https://github.com/knowit/Dataplattform-Hardware)

### Nyttige resources
* [Basic aws-resources overview](https://www.youtube.com/watch?v=TkT4iFRkaZk)
* [Serverless doc](https://serverless.com/framework/docs/providers/aws/guide/serverless.yml/)
* [AWS Cloudformation doc](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
* [Hello world for aws-lambda serverless](https://github.com/knowit/Dataplattform-version2/blob/master/templates/lambda/serverless.yml)