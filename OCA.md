# OCA Housing Court Cases

The `oca` dataset can be added to NYCDB by running:

```
nycdb --download oca
nycdb --load oca
```
## Provenance

The dataset comes from the _Customized Statewide Landlord and Tenant Data Extract (without personally identifying information)_ compiled from information collected in the Office of Court Administration’s (OCA) Universal Case Management System for Local Civil Courts (UCMS-LC).

The original raw data is provided as XML documents and used a nested structure. To make the data more suitable for analysis and allow it to be incorporated into NYCDB it needs to be parsed into a collection of tables. This parsing is done in a separate project, [oca](https://github.com/austensen/oca), where you can learn more that process. 


## Tables

![database-diagram](https://raw.githubusercontent.com/austensen/oca/master/docs/oca-db-diagram.png)

#### `oca_index`
>Basic information about each case. (One row for each case)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>court</td>
	<td>text</td>
	<td>The full name of the court. These include the Bronx, Queens, New York (Manhattan), Richmond (Staten Island), and Kings (Brooklyn) County Civil Courts, as well as the Redhook (Brooklyn) and Harlem (Manhattan) Community Justice Centers.</td>
	</tr>
	<tr>
	<td>fileddate</td>
	<td>date</td>
	<td>Date the index (case) was filed with the Court.</td>
	</tr>
	<tr>
	<td>propertytype</td>
	<td>text</td>
	<td>Indicates whether the property is &#39;Commercial&#39; or &#39;Residential&#39;.</td>
	</tr>
	<tr>
	<td>classification</td>
	<td>text</td>
	<td>The type of case. (Values: &#39;Breach of Warrant of Habitability&#39;, &#39;Non-Payment&#39;, &#39;Article 7A&#39;, &#39;HP&#39;, &#39;Holdover&#39;, &#39;Illegal Lockout&#39;, &#39;Harassment&#39;, &#39;Illegal Activity&#39;, &#39;HP with Harassment&#39;).</td>
	</tr>
	<tr>
	<td>specialtydesignationtypes</td>
	<td>text[]</td>
	<td>A court-defined way to further classify an index (case). There can be multiple designations, so this column is stored as a text array. (Some Values: &#39;NYCHA&#39;, &#39;COOP/CONDO&#39;, &#39;Military&#39;, &#39;UA ZIP&#39;, etc.)</td>
	</tr>
	<tr>
	<td>status</td>
	<td>text</td>
	<td>Current status of the index (case). (Values: &#39;Active - Restored&#39;, &#39;Post Disposition - Appeal Pending&#39;, &#39;Disposed&#39;, &#39;Active - Appeal Pending&#39;, &#39;Disposed - Appeal Pending&#39;, &#39;Active&#39;, &#39;Active - Pending Further Review&#39;, &#39;Post Disposition&#39;)</td>
	</tr>
	<tr>
	<td>disposeddate</td>
	<td>date</td>
	<td>Date the index (case) was disposed (no longer active).</td>
	</tr>
	<tr>
	<td>disposedreason</td>
	<td>text</td>
	<td>The action that disposed of the case. Note that in addition to the broad type of reason there are other specific details included so there are many possible values for this column. However, in this version of the data any personally identifying information has been removed from values in thie column. (Ex: &#39;Motion(1)-Relief: Restore to Possession; Decision: Granted - Index Disposed&#39;, &#39;Judgment with Possession, with Warrant, Execution Stayed 10 days thru 10/12/2018&#39;, etc.)</td>
	</tr>
	<tr>
	<td>firstpaper</td>
	<td>text</td>
	<td>The filing instrument that initiated the index (case). (Values: &#39;Predicate OSC&#39;, &#39;Petition by Attorney&#39;, &#39;Petition by Self Represented Landlord&#39;, &#39;Petition by Self Represented Landlord - DIY&#39;, &#39;Commenced by OSC&#39;, &#39;Transfer From Another Court&#39;, &#39;Tenant Initiated - DIY&#39;, &#39;Tenant Initiated&#39;, &#39;Transfer From Civil Court&#39;, &#39;Commenced by Motion&#39;, &#39;Petition by Attorney Issued by Clerk&#39;)</td>
	</tr>
	<tr>
	<td>primaryclaimtotal</td>
	<td>numeric</td>
	<td>The total dollar amount of the primary claim (sum of all primary claim Cause of Actions).</td>
	</tr>
	<tr>
	<td>dateofjurydemand</td>
	<td>date</td>
	<td> </td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_causes`
>The reasons why this index is before the court. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>causeofactiontype</td>
	<td>text</td>
	<td>(Values: &#39;Violations&#39;, &#39;Article 7A&#39;, &#39;Illegal Lockout&#39;, &#39;Breach of Lease&#39;, &#39;Other&#39;, &#39;Part 137 - Disputed Attorney Fees&#39;, &#39;Breach of Warrant of Habitability&#39;, &#39;Property Damage&#39;, &#39;Non-Payment&#39;, &#39;Use and Occupancy&#39;, &#39;Holdover&#39;, &#39;Drug/Bawdy House (RPAPL 711&amp;715)&#39;, &#39;Harassment with Violations&#39;, &#39;Harassment&#39;)</td>
	</tr>
	<tr>
	<td>interestfromdate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>amount</td>
	<td>numeric</td>
	<td>Dollar amount of the Cause of Action.</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_addresses`
>The address of the properties that the case concerns. (Can be one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>city</td>
	<td>text</td>
	<td>The &#39;city&#39; can be the borough/county or a neighborhood (eg. Jamaica, Flushing, etc.) for the property that the case concerns.</td>
	</tr>
	<tr>
	<td>state</td>
	<td>text</td>
	<td>The state of the property that the case concerns.</td>
	</tr>
	<tr>
	<td>postalcode</td>
	<td>text</td>
	<td>The Zip code for the property that the case concerns.</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_events`
>All the events for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>eventname</td>
	<td>text</td>
	<td>Name of the event. (Some Values: &#39;Stipulation of Discontinuance - Partial&#39;, &#39;Subpoena Issued&#39;, &#39;Income/Property Execution Returned&#39;, &#39;Counterclaim Filed&#39;, &#39;Marshal&#39;s Request for Warrant&#39;, &#39;Index Number Changed&#39;, &#39;Transfer From Civil Court&#39;, &#39;Answer Filed (Self Represented)&#39;, etc.)</td>
	</tr>
	<tr>
	<td>fileddate</td>
	<td>date</td>
	<td>Date filed</td>
	</tr>
	<tr>
	<td>feetype</td>
	<td>text</td>
	<td>(Values: &#39;Collected&#39;, &#39;Exempt&#39;, &#39;Waived by Judge&#39;)</td>
	</tr>
	<tr>
	<td>filingpartiesroles</td>
	<td>text[]</td>
	<td>An array of the filing parties&#39; roles (Some Values: &#39;Petitioner&#39;, &#39;Respondent&#39;)</td>
	</tr>
	<tr>
	<td>answertype</td>
	<td>text</td>
	<td>Type of answer (Values: &#39;Oral&#39;, &#39;Written&#39;)</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_appearances`
>All the appearances for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>appearanceid</td>
	<td>bigint</td>
	<td>Unique identifier for appearances that can be used to link to records in the <code>oca_appearance_outcomes</code> table. This column is not in the original data, but created in the parsing process because there was no suitable identifier. The values in this column may change with future updates, so should not be used to identify records (only for joining <code>oca_appearances</code> and <code>oca_appearance_outcomes</code> tables).</td>
	</tr>
	<tr>
	<td>appearancedatetime</td>
	<td>timestamp</td>
	<td>Date and time of appearance.</td>
	</tr>
	<tr>
	<td>appearancepurpose</td>
	<td>text</td>
	<td>Purpose of the appearance (Ex: &#39;Hearing&#39;, &#39;Conference&#39;, &#39;Motion&#39;)</td>
	</tr>
	<tr>
	<td>appearancereason</td>
	<td>text</td>
	<td>Reason for the appearance (Values: &#39;New Appearance&#39;, &#39;Adjourned&#39;, &#39;Rescheduled&#39;, &#39;Continued&#39;, &#39;System Scheduled&#39;)</td>
	</tr>
	<tr>
	<td>appearancepart</td>
	<td>text</td>
	<td>The Court Part that the appearance is scheduled to.</td>
	</tr>
	<tr>
	<td>motionsequence</td>
	<td>int</td>
	<td>A unique identifier (number) of a motion on this appearance. (Ex: &#39;1&#39;, &#39;2&#39;, ...)</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_appearance_outcomes`
>All the Motion or Non-Motion outcomes associated with the appearances for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>appearanceid</td>
	<td>bigint</td>
	<td>Unique identifier for appearances that can be used to link to records in the <code>oca_appearances</code> table. This column is not in the original data, but created in the parsing process because there was no suitable identifier. The values in this column may change with future updates, so should not be used to identify records (only for joining <code>oca_appearances</code> and <code>oca_appearance_outcomes</code> tables).</td>
	</tr>
	<tr>
	<td>appearanceoutcometype</td>
	<td>text</td>
	<td>The type of outcome for the appearance (Ex: &#39;Reserved Decision&#39;, &#39;Dismissed&#39;)</td>
	</tr>
	<tr>
	<td>outcomebasedontype</td>
	<td>text</td>
	<td>What the outcome is based on (Ex: &#39;Conference&#39;, &#39;Hearing&#39;)</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_motions`
>All the motions for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>sequence</td>
	<td>int</td>
	<td>A unique identifier (number) of a motion on this index. (Ex: &#39;1&#39;, &#39;2&#39;, ...)</td>
	</tr>
	<tr>
	<td>motiontype</td>
	<td>text</td>
	<td>The type of motion (Values: &#39;Order to Show Cause&#39;, &#39;General&#39;, &#39;Ex-Parte&#39;)</td>
	</tr>
	<tr>
	<td>primaryrelief</td>
	<td>text</td>
	<td>(Some Values: &#39;Restore to Possession&#39;, &#39;Restore to Calendar&#39;, &#39;Vacate Judgment&#39;)</td>
	</tr>
	<tr>
	<td>fileddate</td>
	<td>date</td>
	<td>Date filed</td>
	</tr>
	<tr>
	<td>filingpartiesroles</td>
	<td>text[]</td>
	<td>An array of the filing parties&#39; roles (Some Values: &#39;Petitioner&#39;, &#39;Respondent&#39;)</td>
	</tr>
	<tr>
	<td>motiondecision</td>
	<td>text</td>
	<td>The decision for the motion (Some Values: &#39;Granted&#39;, &#39;Denied - Index Disposed&#39;)</td>
	</tr>
	<tr>
	<td>motiondecisiondate</td>
	<td>date</td>
	<td>The date of the decision for the motion.</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_decisions`
>All the decisions for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>sequence</td>
	<td>int</td>
	<td>A unique identifier (number) of a decision on this index. (Ex: &#39;1&#39;, &#39;2&#39;, ...)</td>
	</tr>
	<tr>
	<td>resultof</td>
	<td>text</td>
	<td>What the decision was the result of (Ex: Reserved Decision&#39;, &#39;Courtroom Appearance&#39;, &#39;Arbitration&#39;, &#39;Petitioner’s Request&#39;, &#39;Marshal’s Request&#39;,&#39;Conversion Event&#39;)</td>
	</tr>
	<tr>
	<td>highlight</td>
	<td>text</td>
	<td>Various details of the case (without personally identifying info). This column is formatted vary strangely in the original data, and at this time it is presented as-is here and will take some work to pull out useful pieces. In most cases values for this column start with a one sentence overview such as &#39;Judgment with Possession, with Warrant, No Stay/Issuance Forthwith&#39; followed by some number of key-value pairs separated by newlines (eg. &#39;.....With Prejudice: No&#39;, &#39;.....Based On: Failure to Answer&#39;, &#39;.....Liable: Jointly and Severally&#39;, &#39;.....Amount: $800.00&#39;, etc.). The set of items and their order varies, and some are repeated, some even have further nested values.</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_judgments`
>All the judgments for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>sequence</td>
	<td>int</td>
	<td>A unique identifier (number) of a judgment on this index. (Ex: &#39;1&#39;, &#39;2&#39;, ...)</td>
	</tr>
	<tr>
	<td>amendedfromjudgmentsequence</td>
	<td>int</td>
	<td>The unique identifier (number) of a judgment sequence this judgment was amended from. (Ex: &#39;1&#39;, &#39;2&#39;, ...)</td>
	</tr>
	<tr>
	<td>judgmenttype</td>
	<td>text</td>
	<td>Type of judgment (Ex: &#39;Failure to Answer&#39;, &#39;Failure to Appear&#39;, &#39;Hearing&#39;)</td>
	</tr>
	<tr>
	<td>fileddate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>entereddatetime</td>
	<td>timestamp</td>
	<td> </td>
	</tr>
	<tr>
	<td>withpossession</td>
	<td>boolean</td>
	<td>&#39;true&#39; if a judgment grants possession of property, &#39;false&#39; otherwise.</td>
	</tr>
	<tr>
	<td>latestjudgmentstatus</td>
	<td>text</td>
	<td>(Ex: &#39;Entered&#39;, &#39;Vacated&#39;, &#39;Partially Satisfied&#39;)</td>
	</tr>
	<tr>
	<td>latestjudgmentstatusdate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>totaljudgmentamount</td>
	<td>numeric</td>
	<td> </td>
	</tr>
	<tr>
	<td>creditorsroles</td>
	<td>text[]</td>
	<td>An array of the creditors&#39; roles (Ex: &#39;Petitioner&#39;, &#39;Respondent&#39;)</td>
	</tr>
	<tr>
	<td>debtorsroles</td>
	<td>text[]</td>
	<td>An array of the debtors&#39; roles (Ex: &#39;Petitioner&#39;, &#39;Respondent&#39;)</td>
	</tr>
	</tbody></table>
</details>
<br>

#### `oca_warrants`
>All the warrants associated with the judgments for each case. (Can be zero, one, or more entries for each case.)

<details>
 <summary>Click to Expand the Data Dictionary</summary>
	<table class="table table-bordered table-hover table-condensed">
	<thead><tr><th title="Field #1">column_name</th>
	<th title="Field #2">data_type</th>
	<th title="Field #3">description</th>
	</tr></thead>
	<tbody><tr>
	<td>indexnumberid</td>
	<td>text</td>
	<td>Unique number to identify the index (case). In this version of the data without personally identifying information, the true case index number that can be used to look up a specific case is replaced by a random number that only identifies a case within this dataset.</td>
	</tr>
	<tr>
	<td>judgmentsequence</td>
	<td>int</td>
	<td>A unique identifier (number) of a judgment on this index. (Ex: &#39;1&#39;, &#39;2&#39;, ...). Can be used along with indexnumberid to identify records in the <code>oca_judgments</code> table.</td>
	</tr>
	<tr>
	<td>sequence</td>
	<td>text</td>
	<td>A unique identifier (letter) of this warrant on the judgment. (Ex: &#39;A&#39;, &#39;B&#39;, ...)</td>
	</tr>
	<tr>
	<td>createdreason</td>
	<td>text</td>
	<td>(Values: &#39;Original Issuance&#39;, &#39;Re-issued&#39;, &#39;Duplicate Original&#39;, &#39;Amended&#39;)</td>
	</tr>
	<tr>
	<td>ordereddate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>issuancetype</td>
	<td>text</td>
	<td>Indicates whether the warrant can be issued forthwith or that the issuance is stayed. (Ex: &#39;No Stay/Issuance Forthwith&#39;, &#39;Stayed - Number of Days&#39;)</td>
	</tr>
	<tr>
	<td>issuancestayeddate</td>
	<td>date</td>
	<td>Date issuance is stayed until.</td>
	</tr>
	<tr>
	<td>issuancestayeddays</td>
	<td>int</td>
	<td>A number of days the issuance is stayed until.</td>
	</tr>
	<tr>
	<td>issueddate</td>
	<td>date</td>
	<td>The date this warrant was signed, thereby issuing the warrant.</td>
	</tr>
	<tr>
	<td>executiontype</td>
	<td>text</td>
	<td>Indicates whether the execution of the warrant is stayed or not. (Ex: &#39;No Stay&#39;, &#39;Stayed - Per Stipulation/Order&#39;)</td>
	</tr>
	<tr>
	<td>executionstayeddate</td>
	<td>date</td>
	<td>Date execution is stayed until.</td>
	</tr>
	<tr>
	<td>executionstayeddays</td>
	<td>int</td>
	<td>A number of days the execution is stayed until.</td>
	</tr>
	<tr>
	<td>marshalrequestdate</td>
	<td>date</td>
	<td>The date the Marshal’s Request was filed.</td>
	</tr>
	<tr>
	<td>marshalrequestrevieweddate</td>
	<td>date</td>
	<td>The date the Marshal’s Request for judgment and warrant was reviewed.</td>
	</tr>
	<tr>
	<td>enforcementagency</td>
	<td>text</td>
	<td>The Enforcement Agency responsible for enforcing the warrant.</td>
	</tr>
	<tr>
	<td>enforcementofficerdocketnumber</td>
	<td>text</td>
	<td>Enforcement Officer’s internal Docket Number (not related to UCMS-LC).</td>
	</tr>
	<tr>
	<td>propertiesonwarrantcities</td>
	<td>text[]</td>
	<td>An array of the cities of the properties that are covered by the Warrant.</td>
	</tr>
	<tr>
	<td>propertiesonwarrantstates</td>
	<td>text[]</td>
	<td>An array of the states of the properties that are covered by the Warrant.</td>
	</tr>
	<tr>
	<td>propertiesonwarrantpostalcodes</td>
	<td>text[]</td>
	<td>An array of the Zip codes of the properties that are covered by the Warrant.</td>
	</tr>
	<tr>
	<td>amendeddate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>vacateddate</td>
	<td>date</td>
	<td> </td>
	</tr>
	<tr>
	<td>adultprotectiveservicesnumber</td>
	<td>text</td>
	<td> </td>
	</tr>
	<tr>
	<td>returneddate</td>
	<td>date</td>
	<td>Date that the Warrant was returned from the Enforcement Agency.</td>
	</tr>
	<tr>
	<td>returnedreason</td>
	<td>text</td>
	<td>(Ex: &#39;Executed with Eviction&#39;, &#39;Withdrawn&#39;)</td>
	</tr>
	<tr>
	<td>executiondate</td>
	<td>date</td>
	<td>Date that the Warrant was executed by the Enforcement Agency.</td>
	</tr>
	</tbody></table>
</details>
<br>


## Example queries

