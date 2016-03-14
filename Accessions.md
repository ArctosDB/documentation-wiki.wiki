<a name="top"></a>

<div class="anchors">[Accession Number](#accn_number) [How Obtained?](#accn_type) [Accession Status](#accn_status) [Public](#public) [Estimated Count](#estimated_count) [Container](#container) [Alerts](#notification) [Data Entry Considerations](#dataentry)</div>

An accession is a transaction that conveys a specimen, or (commonly) a group of specimens received from one source at one time, to a collection.  As an administrative (rather than biological) entity, an accession can be delimited by administrative criteria such as previous title, applicable [permits](../permit), or association with a particular [project](../projects/).  In general, accessioning is the first step of incorporating specimens into a collection and indicates that the museum has accepted custody of (if not title to) the accessioned material. Accessioning generally precedes cataloging.  Therefore, it is unnecessary to have specimen data in order to create an accession.  Nevertheless, the nature and disposition of the specimen data should be recorded in order to assure that the data can eventually be located for purposes of cataloging.<a class="infoLink" name="accn_number"></a>

<div class="fldDef">Accn . accn_number VARCHAR2(60) not null</div>

**Accession Number** is a text string assigned to identify the specific accession.  This is under revision at this writing.<a class="infoLink" name="accn_status"></a>

<div class="fldDef">Accn . accn_status VARCHAR2(20) not null</div>

**Status** indicates whether or not the accession is cataloged or not.  "Complete" indicates that the disposition of specimens can be determined from individual specimen records.  "In process" indicates that at least some of the material is still being stored and labeled by accession number. <a class="infoLink" name="public"></a>The Public? flag allows accession data to be displayed in a public (open to non-operators) page, currently linked to from Specimen Results. This is useful for displaying accession-level Media, such an UAM Earth Science accession and locality card scans.<a class="infoLink" name="agent_type"></a>

<div class="fldDef">Accn . accn_type VARCHAR2(35) not null [ctAccn_Type](http://arctos.database.museum/info/ctDocumentation.cfm?table=ctAccn_Type)</div>

**How obtained?**  This is a means of acquiring the specimens, such as "gift," "salvaged," and "purchased."  The field needs a more rigorous definition; several of the values in this field are really agents (agencies, organizations), and should be reflected in "Received From" (below). **Received From** is the name of the agent who (or which) provided the described material to the museum.  Whenever possible, this should be the name of a person, _i.e.,_ the person within an agency rather than the name of the agency.<a class="infoLink" name="agent_type"></a>

<div class="fldDef">Accn . Received_Date DATE not null</div>

**Received Date** is the day that the accessioned material was received by the museum.  Must be a valid date.  Default could be the system date when the record was created. **Entry Date** is the day that the accession record was created. Must be a valid date. Default could be the system date when the record was created.  {Do we need this? Should it be a stored system date, and not necessarily displayed in normal applications?}<a class="infoLink" name="remarks"></a>

<div class="fldDef">Trans . Trans_Remarks VARCHAR2(4000) null</div>

**Remarks** is a place for expanding a description of the conditions of acceptance, or for instructions in processing the material.  For example, "Take 50 gram subsamples for fatty-acid analysis." <a name="estimated_count"></a>Estimated Count is an integer expressing approximately how many specimens can be expected as part of an accession. <a name="container"></a>Accession Containers are Containers which hold unprocessed material, e.g., bags of frozen mice can be made Containers and scanned into freezers. <a name="notification"></a>Email is sent on every annual anniversary of Transaction Data for accessions which are not "closed" but contain no specimens. [](#top)**Data Entry Considerations** You can catalog records in "your collection" that have been accessioned by another collection.  For data entry (through either the data-entry application or the bulkloader) indicate the accession that you wish to use, but put brackets around the part of the accession "number" that indicates the collection.  This effectively tells the bulkloader, "ignore the collection (collection_cde + institution_acronym) to which this record is going to be appended, and indicate the accession based on what is in the brackets." (Though that accession must be present in Arctos.)  Examples include:

*   A UAM Mammal Observation being entered into a UAM Mammal accession
*   An MVZ Bird being entered into an MVZ Mammal accession
*   An MSB parasite host being entered into an MSB parasite accession

Example Usage is follows. Collections are in <span style="font-style: italic;">italics</span>.

*   Desired accession: <span style="font-style: italic;">UAM:Mamm</span> 1234.123.Mamm
*   New Specimen: <span style="font-style: italic;">UAMObs:Mamm</span> 9876
*   Default accession: <span style="font-style: italic;">UAMObs:Mamm</span> 1234.123.Mamm <span style="font-size: 85%;">(Does not and should not exist)</span>
*   Value to enter for Accession: **[UAM:Mamm]1234.123.Mamm**

*   Desired accession: <span style="font-style: italic;">MVZ:Birds</span> 14508
*   New Specimen: <span style="font-style: italic;">MVZ:Bird</span> 183000 -Value to enter for Accession: 14508
*   New Specimen: _MVZ:Mamm_ 250000 -Value to enter for Accession: **[MVZ:Bird]14508**
*   New Specimen: _MVZObs:Bird_ 10 -Value to enter for Accession: [MVZ:Bird]14508

*   Desired accession: _MSB:Para_ 2012.123.Para
*   New Specimen: _MSB:Host_:9876
*   Default accession: _MSB:Host_ 2012.123 (Does not and should not exist)
*   Value to enter for Accession: **[MSB:Para]2012.123.Para**