This page contains software architecture documentation of the 121 Service, which is the server-side "back-end" of the system.

The 121 Service is described in the following diagrams:
- "As is" 121 Service Entity Relationship Diagram (ERD): a diagram describing the current structure of the persistent data.
- "As is" 121 Service Module Diagram: TODO: add brief description

## "As is" 121 Service Entity Relationship Diagram (ERD)

[[/images/121-service-erd.png|As is ERD 121 Service]]

## "As is" 121 Service Module Diagram

Note that the ActionModule and UserModule are omitted from the diagram, because they are imported in almost all other modules, which would negatively affect readability of the diagram, while their functionality is quite straight-forward.

```mermaid
graph LR
  ProgramModule-->SmsModule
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
  CronjobModule-->IntersolveVisaModule
  IntersolveVisaModule-->TransactionsModule
  IntersolveVisaModule-->MessageModule
  RegistrationsModule-->LookupModule
  RegistrationsModule-->ProgramModule
  RegistrationsModule-->FspModule
  RegistrationsModule-->MessageModule
  RegistrationsModule-->IntersolveVisaModule
  RegistrationsModule-->RegistrationChangeLogModule
  ExportMetricsModule-->ProgramModule
  ExportMetricsModule-->RegistrationsModule
  ExportMetricsModule-->PaymentsModule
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
  CommercialBankEthiopiaModule-->TransactionsModule
  PaymentsModule-->RegistrationsModule
  ExportMetricsModule-->TransactionsModule
  ExportMetricsModule-->IntersolveVisaModule
  ExportMetricsModule-->IntersolveVoucherModule
  ExportMetricsModule-->RegistrationChangeLogModule
  WhatsappIncomingModule-->ImageCodeModule
  WhatsappIncomingModule-->IntersolveVoucherModule
  WhatsappIncomingModule-->WhatsappModule
  EspocrmModule-->RegistrationsModule
```


> This graph will be automatically generated in development-mode in `services/121-service/module-dependencies.md` and will end up in the master branch on GitHub.
> A human being then has to copy-paste the contents of that file into the Wiki page source above.