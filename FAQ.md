## General
- Q: I also don't understand the interaction between "Build Starting Points" and "Batch Trace" in detail yet. Is there a more detailed description or perhaps some kind of flowchart that shows the relationships between the two tools and their parameters?
  - A: It is simply a tool to help build out the input to Batch Trace.  The results of Build Starting Points are the input starting points to Batch Trace.  The batch trace requires a list of starting locations.  The class that defines these has a required schema(which is FeatureGlobalID, PercentAlong and TerminalID) (shape is not required).  The batch trace is just a front end to UN Trace.  So the Batch Trace uses this class and generates X number of starting point and barriers FC’s to feed Trace.  The subnetwork field can be specified as the group by field, which I will change the default field name to match this.  So if you have 10 rows in the class, 4 has a value of Foo in the subnetwork name and 6 have a value of Bar, internally the tool creates 2 Feature Classes, one with all the Bar rows and one with all the Foo rows.  Two traces will be run against the UN, one with Foo, one with Bar 
- Q: The case we presented to you, the creation of electric circuits - what kind of trace would you use here to get the desired result?
  - A: You need to define it, I would guess a find connected trace with barriers at the items that enter the substation.  

## Debugging
- You can enable the debug log, but pasting the following code in the python window
```py
import logging;logging.getLogger('udms').setLevel('DEBUG')
```

## Build Starting Points
- Q: This also includes the “starting points table schema” you mentioned - this is the point feature class "UN_Temp_Starting_Points" in the FGDB "Default.gdb", correct?
  - A: Yes you can use that, that has the required schema.  The Build Starting Points tool also has the option to create a new output, which is the required schema for Batch Trace too.
- Q: In the second example of "Build Starting Points" - how to fill the "Subnetwork Name" field in the "Starting Points" table?
  - A: Add a field, calc a field, use the OID field, completely up to you.  This field is the Group By field.  It groups all rows by this field and uses them to create the starting points for that iteration of the trace.  So in your example below, the subnetwork name is all the same, so all 6 of those records will be uses as starting points for the trace.  
  - Notes: this field has be renamed to _GroupBy_
- Q: What is the meaning of the "Result Trace Config" field in "Build Starting Points" tool?
  - A: This is the trace config that is stored in the output table per row.  When running the batch trace, you need to define what trace configuration is being used.  This can come from that field that stores the trace config from Build Starting Points
- Q: You talk about the "standard starting points tool" - is that the "Trace Locations" function?
  - A: Yes, The utility networks starting/trace locations.  When you click the ribbon, this create two classes in your default database.  You can use them as a input
- Q: In the video you fill the attribute field “SectionName” (-> Output Name Field) manually. Is it possible to have the field filled automatically?
  - A: This field can be populated from the features in the starting locations input.  For instance, if you select the electric conductors, and they have a section ID field, you can specify this and that value will be stored.
- Q: In the case of trying to use the Batch Trace to trace sections, how do I set up my starting points?
  - A: First, you need to identify the borders of an electric section.  These features need to be loaded into the starting point schema.  You will need to group these rows together using a field.  The build starting points can use information from is inputs and store this in the _GroupBy_ field.  
- Q: The "New Trace Result Class" is generated on-the-fly. How are the fields of this feature class defined/specified, especially when different classes are selected at "Only Store Results From"?
  - A: The schema for the output is hardcoded in the tool.  This is based on the Utility Networks starting locations class with some additions.  
  - A: Only Store Results From does not affect the schema, only the rows stored in the results
- Q: Likewise, if you append the result of a second trace to this Result Class with "Append Results to Existing Class" – what about the attributes of the result class?
  - The tool is expecting a known schema, if the required fields are not present, the tool will error.  
- Q: Your "New Trace Result Class" is called "sp", why is it displayed in the Attribute Table with "Starting Points"?
  - A: The output class alias is hard coded to Starting Points 
- Q: What exactly does the trace configuration "FindSectionDevicesWithCables" do?
  - A: This is a trace configuration in the Electric 2022 Model(planned release is July) that returns the cables with the section devices.  This is useful to reduce the number of traces required, because if a cable is returned in a trace, it does not need to be traced to determine which section it is in. 
- Q: If I use one of the Utility Network feature classes for "Starting Points or Line Layer", will only the objects selected in this feature class be used for the trace?
  - A: Yes, if you experience otherwise, please log a bug.  Make sure you select the layer from the table of contents 
- Q: How come that after the trace in the result class the field "Subnetwork Name" is filled and where does this field and its content come from?
  - A: This field is not called _GroupBy_.  This is calculated from a value on the input rows.  
- Q: What is the meaning/function of the "Group By Field"?
  - A: This extracts a value from the Starting Points or Line Layers and stores it in the outputs to group them together.  This is how you know which results are related. 
- Q: Does the "Build Starting Points" tool make sure that there is a "Trace Configuration" field in the result class or do I have to create it manually? 
  - A: There is no validation at this point, it just stores the value you specified. 
- Q: Could you tell me the detail of the field “Flag Type”? How does “Batch Trace” utilize the info stored in the field?
  - A: This tells the Batch Trace how to use the row.  You can use the row as a flag, barrier(filter or not) or both.  
- Q: There is no option to set “Flag Type” in “Batch Trace” tool. Is it hard-coded? 
  - A: Yes, this is hard coded to starting point.
  - Notes: Issue logged to expose this
- Q: What is the exact field name of “Flag Type” (assuming it’s alias)? What is the possible value? (coded value domain?)
  - A: FlagType, Short Integer:  
    - 0: Barrier
    - 1: Filter Barrier
    - 2: Starting Point
    - 3: Starting Point &amp; Barrier
    - 4: Starting Point &amp; Filter Barrier

## Batch Trace
- Q: In the function "Batch Trace" you set in the parameter "Trace Configuration Name or Field" the value "Field: TraceConfigName". What does this value refer to? (I see a table "Starting Points" in the video, but there a field is called "Trace Configuration..."). And where is this "Starting Points" table to be found?
  - A: Field:xxxx uses that field from the Starting Points table, so in the table below, it will get the trace config called SectionTraceConfig.  The core starting points table does not have this field, if you want to define it per starting point, you would need to extend that schema, add the field and calc it.
- Q: In the case of trying to use the Batch Trace to trace sections, do I store the section name in a field for the starting points?
  - A: Yes, you will want to select that field as the _Group Field_ parameter.  This will loop over the starting locations and group all the ones with the same value in this field.
- Q: We want to aggregate the trace result for each circuit. How do we get the circuit name to the aggregated geometry (for later labeling)?
  - A: You should group your starting points by the Circuit Name and select this field for the Group Field  
- Q: You describe that you store "Summaries as part of that trace into that aggregate results". By "aggregate results" do you mean the aggregate geometry?
  - A: Yes.  All _Functions_ defined in the Trace Configurations are stored in a single text field in the aggregate geometry.
