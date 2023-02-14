>

love Java and open source

<div style="width:150px; height:100px">
![](https://avatars.githubusercontent.com/u/32553924?v=4)
</div>



```plantuml

class Occurrence {
	# id : String
	- declarationDate : Date 
	- occurrenceDate : Date
	- risk : String 
	- eventGeneratingLabel : String 
	- eventGeneratingDate : Date 
	- thirdParty : Boolean 
	- creationDate : Date 
	- createdBy : String 
	- updateDate : Date 
	- updatedBy : String 
	~ victimId : String 
	~ declaringId : String 
	~ organisationId : String 
	~ contracIds : Array 
	~ membershipIds : Array 
	+ status : Status 
	+ documentsStatus : DocumentStatus 
}

class Sinister {
	# id : String
	# OccurrenceId : String
	- creationDate : Date 
	- createdBy : String 
	- updateDate : Date 
	- updatedBy : String 
	~ membershipId : String
	~ declaringId : String 
	~ organisationId : String 
	+ status : Status
	+ documentsStatus : DocumentStatus 
}

class Benefit {
	# id : String
	# SinisterId : String
	~ guaranteeId : String
	~ workStoppingNature : String
	~ salaryMaintenance : Boolean
	~ firstWorkStopping : Boolean
	~ referenceGrossSalary : Long
	~ guaranteeId : String
	- creationDate : Date 
	- createdBy : String 
	- updateDate : Date 
	- updatedBy : String 
	+ status : Status
	+ documentsStatus : DocumentStatus 
}

class BenefitCalculation {
	# id : String
	- calculationPeriodicity : String
	- grossSalary : Double
	- grossIJSS : Double
}

class Salary {
	# id : String
	- salaryMonthName : String
	- grossSalaryAmount : String
}

class Indemnity {
	# id : String
	# BenefitId: String
	- startDate : Date
	- endDate : Date 
	- grissUJSS : Double
	- maintenanceAmount : Double 
	- baseAmount : Double 
	- revalueAmount : Double 
	- amount : Double 
	- indemnityDescription: String
}


class PaymentBeneficiaries {
	# id : String
	# IndemnityId: String
	# ref: String
	- startDate : Date
	- endDate : Date 
	- amount : Double
}

	
class PaymentRecipients {
	# id : String
	# ref: String
	- paymentMethod : String
	- paymentId : String
	- notificationMethod : String
	- notificationId : String
	- paymentStatus : String
}

class Reglement {
	# id : String
}

class PaymenHistoric {

}
	

class Document {
  # id : String 
	- survenanceId: String
	- gdpRef: String 
	- url: String 
	- docName: String 
	- receptionDate: Date
	- format: String 
	- typeCode: String 
	- refId : String 
	- refType : AggregateType 
}

class DocumentAssignment {
  # id : String 
	- parentId : String 
	- parentType : AggregateType 
	- ligneCode: JsonB
}

class Note {
  # id : String 
  - externalId : String 
	- refId : String 
	- refType : AggregateType 
  - body : String
	- createdBy : String 
	- creationDate : Date 
	- updateDate : Date 
	- updatedBy : String 
}

enum Status {
  IN_PROGRESS
  DOCUMENTS_WAITING
  DOCUMENTS_TO_BE_PROCESSED
  VALIDATED
  REFUSE
  CLOSED
}

enum DocumentStatus {
	ASKED
	RECEIVED
	NOT_RECEIVED
}

enum AggregateType {
	OCCURRENCE
	SINISTER
	BENEFIT
	INDEMNITY
}

Occurrence "0..*" -down-> "0..*" Occurrence
Occurrence  "1..1" -- "0..*" Sinister
Sinister  "1..1" -- "0..*" Benefit

Benefit "1..1" --right-- "0..1" BenefitCalculation
BenefitCalculation "1..1" ---right--- "0..*" Salary

Benefit "1..1" --- "0..*" Indemnity

Indemnity "1..1" --right "0..*" Reglement
Indemnity "1..1" --- "0..*" PaymentBeneficiaries

Reglement "0..1" ---- "1..1" PaymentBeneficiaries
PaymentBeneficiaries "1..1" -left- "0..*" PaymentRecipients

PaymentRecipients -- "0..*" PaymenHistoric

Document "1..1" -- "0..*" DocumentAssignment
Document -- Occurrence


```



<img src="https://avatars.githubusercontent.com/u/32553924?v=4" style="border-radius: 50% !important; border: var(--primer-borderWidth-thin, 1px) solid var(--color-border-default) !important;box-shadow: 0 0 0 1px var(--color-avatar-border);width: 120px;"/>


