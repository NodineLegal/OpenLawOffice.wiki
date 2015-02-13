Many attorneys and firms will establish contracts with legal service consumers based on contractual representation for more than one case.  For instance a municipal or county government may have an obligation to provide counsel for indigent defendants and may contract with an attorney or firm.  These agreements may take many different forms and consist of many different terms.  Common terms include a set fee over a set period of time or a set fee for each case.  For instance $250 per case or $2000 per month for any and all services required.  The current structure supports a $250/case agreement as the attorney could just enter a fee of $250 and then make all time non-billable upon entry.  However, the current structure does not adequately support a per month or per year agreement.  To support this type of agreement we need some way of grouping matters and applying a fee to those groups.

From the user perspective these groups should be able to have matters associated to them.  The best way I can conceive would be either (1) from within the matter or (2) from an interface wherein multiple matters may be selected.  This allows a grouping and the fee may be applied to the grouping.  This will have an impact on the billing interface in that any matter which is contained within one of these groups should not be independently displayed for billing.

This will also demand review of the current relationship between an invoice and a matter.  Currently, there is no direct relationship between an invoice and a matter.  Although, under the current system, it makes sense that an invoice would have a 1:1 relationship with a matter as the invoice could just incorporate much of the same coding and layout of the timesheets.  This 1:1 relationship model could be adopted even when using the billing by groupings, it would just necessitate an invoice for each matter.  The difficulty would come in determining how to apply an amount due.  Would it be on a "master" invoice or split between them all?  The easier solution is to have one invoice per billing group.

Regarding billing scheduling - May need to change this later.  Some examples below, at this point the system will support monthly billing.

Use case: The city of "C" pays attorney "A" $2000 per month to handle it's indigent defense docket.  A creates a billing group "BG" to which all matters are assigned as applicable under the contract.  A configures the billing interval for the BG.  The BG then appears when necessary, as necessary under billing.  When billed, the invoice is generated for the BG without details of times.  A may select to prepare an entire listing of timesheets or simply a summary to accompany the invoice.  

Below are some examples from the Azure SDK modeling job recurrence:

JobRecurrence - https://github.com/Azure/azure-sdk-for-net/blob/master/src/SchedulerManagement/Generated/Models/JobRecurrence.cs

JobRecurrenceFrequency - https://github.com/Azure/azure-sdk-for-net/blob/master/src/SchedulerManagement/Generated/Models/JobRecurrenceFrequency.cs

JobRecurrenceSchedule - https://github.com/Azure/azure-sdk-for-net/blob/master/src/SchedulerManagement/Generated/Models/JobRecurrenceSchedule.cs

JobScheduleDay - https://github.com/Azure/azure-sdk-for-net/blob/master/src/SchedulerManagement/Generated/Models/JobScheduleDay.cs

JobScheduleMonthlyOccurrence - https://github.com/Azure/azure-sdk-for-net/blob/master/src/SchedulerManagement/Generated/Models/JobScheduleMonthlyOccurrence.cs


