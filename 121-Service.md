This page contains software architecture documentation of the 121 Service, which is the server-side "back-end" of the system.

The 121 Service is described in the following ways:
- 121 Service Entity Relationship Diagram (ERD): a diagram describing the current structure of the persistent data. See below.
- 121 Service Module Diagram: TODO: add brief description. See below.
- 121 Service Queues: a UML Class Diagram with an information model of the Redis Queue.
- 121 Service API: a Swagger UI generated from the code, when you have the 121 Service running locally probably at: http://localhost:3000/docs/

## 121 Service Entity Relationship Diagram (ERD)

[[/images/121-service-erd.png|ERD 121 Service]]

## 121 Service Module Diagram

Note that the ActionModule and UserModule are omitted from the diagram, because they are imported in almost all other modules, which would negatively affect readability of the diagram, while their functionality is quite straight-forward.

```mermaid
graph LR
  ProgramModule-->SmsModule
  ProgramModule-->FspModule
  ProgramModule-->LookupModule
  ProgramModule-->ProgramAttributesModule
  MessageTemplateModule-->ProgramAttributesModule
  CronjobModule-->WhatsappModule
  WhatsappModule-->ImageCodeModule
  WhatsappModule-->MessageTemplateModule
  CronjobModule-->IntersolveVoucherModule
  IntersolveVoucherModule-->ImageCodeModule
  IntersolveVoucherModule-->TransactionsModule
  TransactionsModule-->QueueMessageModule
  QueueMessageModule-->ProgramAttributesModule
  TransactionsModule-->MessageTemplateModule
  IntersolveVoucherModule-->WhatsappModule
  IntersolveVoucherModule-->QueueMessageModule
  IntersolveVoucherModule-->MessageTemplateModule
  CronjobModule-->IntersolveVisaModule
  IntersolveVisaModule-->TransactionsModule
  IntersolveVisaModule-->QueueMessageModule
  CronjobModule-->CommercialBankEthiopiaModule
  CommercialBankEthiopiaModule-->TransactionsModule
  RegistrationsModule-->LookupModule
  RegistrationsModule-->ProgramModule
  RegistrationsModule-->FspModule
  RegistrationsModule-->QueueMessageModule
  RegistrationsModule-->IntersolveVisaModule
  RegistrationsModule-->RegistrationChangeLogModule
  MessageModule-->WhatsappModule
  MessageModule-->SmsModule
  MessageModule-->QueueMessageModule
  MessageModule-->IntersolveVoucherModule
  MessageModule-->MessageTemplateModule
  MessageModule-->ProgramModule
  MetricsModule-->ProgramModule
  MetricsModule-->RegistrationsModule
  MetricsModule-->PaymentsModule
  PaymentsModule-->FspModule
  PaymentsModule-->IntersolveVoucherModule
  PaymentsModule-->IntersolveVisaModule
  PaymentsModule-->IntersolveJumboModule
  IntersolveJumboModule-->TransactionsModule
  PaymentsModule-->AfricasTalkingModule
  AfricasTalkingModule-->TransactionsModule
  PaymentsModule-->BelcashModule
  BelcashModule-->TransactionsModule
  PaymentsModule-->TransactionsModule
  PaymentsModule-->BobFinanceModule
  BobFinanceModule-->TransactionsModule
  PaymentsModule-->UkrPoshtaModule
  UkrPoshtaModule-->TransactionsModule
  PaymentsModule-->VodacashModule
  VodacashModule-->TransactionsModule
  PaymentsModule-->SafaricomModule
  SafaricomModule-->TransactionsModule
  PaymentsModule-->CommercialBankEthiopiaModule
  PaymentsModule-->RegistrationsModule
  PaymentsModule-->ProgramModule
  MetricsModule-->TransactionsModule
  MetricsModule-->IntersolveVisaModule
  MetricsModule-->IntersolveVoucherModule
  MetricsModule-->RegistrationChangeLogModule
  MessageIncomingModule-->ImageCodeModule
  MessageIncomingModule-->IntersolveVoucherModule
  MessageIncomingModule-->WhatsappModule
  MessageIncomingModule-->QueueMessageModule
  MessageIncomingModule-->MessageTemplateModule
  NoteModule-->RegistrationsModule
```


> This graph will be automatically generated in development-mode in `services/121-service/module-dependencies.md` and will end up in the master branch on GitHub.
> A human being then has to copy-paste the contents of that file into the Wiki page source above.


## 121 Service Queues

[[/images/121-service-queues.drawio.png|Queues 121 Service]]