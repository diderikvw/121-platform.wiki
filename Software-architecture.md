This software architecture section focuses on a selected range of topics. It only focuses on components/scenarios/topics/etc. that are most relevant, which makes the value of maintaining it outweigh the costs.

The intended audience is at the moment mostly the 121 Development Team itself, to enable the development process. But the content is definitely relevant to any party with a technical or conceptual interest in the 121-platform.

Understanding of UML diagrams and terminology is assumed.

Software architecture topics
- [[Requirements]]
- [[Actors]]
- [[Business Processes]]
- [[Elementary Business Processes]]
- [[Scenarios]]
- [[Person Affected Status]]
- [[Entity Relationship Diagram]]

## "As is" 121 Service Data Model

[[/images/121-service-as-is-data-model.png|As is Data Model 121 Service]]

The draw.io file can be found in this path of the wiki repo images/source/121-service-as-is-data-model.drawio

## "As is" 121 Service Module Diagram

```mermaid
graph LR
  ProgramModule-->SmsModule
  ProgramModule-->VoiceModule
  ProgramModule-->FspModule
  ProgramModule-->LookupModule
  CronjobModule-->WhatsappModule
  WhatsappModule-->ImageCodeModule
  CronjobModule-->IntersolveVoucherModule
  IntersolveVoucherModule-->ImageCodeModule
  IntersolveVoucherModule-->TransactionsModule
  TransactionsModule-->MessageModule
  MessageModule-->WhatsappModule
  MessageModule-->SmsModule
  IntersolveVoucherModule-->WhatsappModule
  RegistrationsModule-->LookupModule
  RegistrationsModule-->ProgramModule
  RegistrationsModule-->FspModule
  RegistrationsModule-->MessageModule
  ExportMetricsModule-->ProgramModule
  ExportMetricsModule-->RegistrationsModule
  ExportMetricsModule-->PaymentsModule
  PaymentsModule-->FspModule
  PaymentsModule-->IntersolveVoucherModule
  PaymentsModule-->IntersolveVisaModule
  IntersolveVisaModule-->TransactionsModule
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
  PaymentsModule-->RegistrationsModule
  ExportMetricsModule-->TransactionsModule
  WhatsappIncomingModule-->ImageCodeModule
  WhatsappIncomingModule-->IntersolveVoucherModule
  WhatsappIncomingModule-->WhatsappModule
```

> This graph will be automatically generated in development-mode in `services/121-service/module-dependencies.md`.
> The contents of that file should be saved above.

## "As is" 121 Service API Diagram

[[/images/121-service-as-is-api-diagram.png|As is API Diagram 121 Service]]

The draw.io file can be found in this path of the wiki repo images/source/121-service-as-is-api-diagram.drawio

## "To be" Diagram 121 Service

[[/images/121-service-to-be-class-diagram.png|To be Diagram 121-service]]

The draw.io file can be found in this path of the wiki repo images/source/121-service-to-be-class-diagram.drawio
