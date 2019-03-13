Through strictly not part of `ticdat`, this is a convenient public place to document the magics that allow the Jupyter-style AMPL notebook to access data on the Opalytics Cloud Platform. Moreover, the magics documented here are very similar to the `copy_to_ampl`, `set_ampl_data`, and `copy_from_ampl_variables` subroutines that are part of `ticdat.PanDatFactory`. 

### set_data

Populates an AMPL model with data from an OCP table. Takes the following 2 mandatory and 2 optional arguments.
* table_name : Name of a table associated with the current inputset.
* pk_fields : Either a list of primary key field names (for tables with multi-field primary keys) or a single primary key field name. The cardinality of pk_fields should be consistent with the AMPL param and set objects that are being populated.
* field_renamings : A mapping of table field name to AMPL param name. Can map onto False for data fields that should not be passed to the AMPL model. Use {} if this argument is to be skipped but set_name is to be used.
* set_name : The name of the AMPL set that should be populated by the primary key entries of this table. Omit this argument if this table is not populating an AMPL set. 

Examples:

```
%%set_data ("Categories", "Name", 
            {"Min Nutrition": "n_min", "Max Nutrition": "n_max"}, 
            "CAT")
```

This populates the diet model with the data from the Categories table.  This table has a single primary key field, "Name". The "Min Nutrition" field needs to populate `param n_min` and the "Max Nutrition" field needs to populate `param n_max`. The "Name" field itself needs to populate `set CAT`.

```
%%set_data ("Nutrition Quantities", ("Food", "Category"), {"Quantity": "amt"})
```

This populates the diet model with the data from the "Nutrition Quantities" table. This table has two primary key fields, "Food" and "Category". The "Quantity" field needs to populate `param amt`.


```
%%set_data ("Nodes", "Name", {}, "NODES")
```

This populates the netflow model with the data from the "Nodes" table. There are no data fields in the Nodes table and thus no need for any fields to be renamed. The "Name" field itself needs to populate `set Nodes`. 

### get_data

Creates a tabular report from an AMPL variable. Takes the following mandatory arguments. 

* variable_name : The name of the AMPL variable whose solve results are being read. This will also be the name of the tabular report that is created.
* pk_fields : Either a list of primary key field names (for tables with multi-field primary keys) or a single primary key field name. The cardinality of pk_fields should be consistent with the cardinality of the indexing of  variable_name in the AMPL model.
* data_field : The name of the data field in the resulting tabular report.

Will only create rows non-zero data results. 

Examples

```
%%get_data("Buy","Food","Quantity")
```

Reads the amounts of foods to buy from the diet model. Creates a report named "Buy" from the Buy variable. This report will have two fields. The "Food" field will hold the names of the foods, and the "Quantity" field will hold the quantity of food to purchase.

```
%%get_data("Flow",("Commodity", "Source", "Destination"),"Flow")
```

Reads the shipment results from the multi-commodity network flow model. Creates a report named "Flow" from the Flow variable. This report will have four fields. The "Commodity" field will hold the relevant commodity to ship, the "Source" field will hold the node that is the source for this shipment, and the "Destination" field will hold the node that is the destination for this shipment. The "Flow" field will hold the shipment amount.

### get_objective

Creates a KPI report from the objectives of an AMPL model. Will create a tabular report with two fields - one for the name of the KPI one for the value of the KPI. Takes the following one mandatory argument and two optional arguments.

* objective_mapping - a mapping from the name of the KPI to the name of the AMPL objective.
* key_field - field name of the KPI name. Defaults to "Key".
* value_field - field name of the KPI value. Defaults to "Value".

Example:

```
%%get_objective({"Total Cost":"Total_Cost"})
```

Creates a single record KPI report with fields "Key" and "Value.

### save_solution

Creates a solution in the current inputset of the notebook populated by the reports created by calling `%%get_data` and `%%get_objective`. Doesn't accept any arguments.

Example
```
%%save_solution()
```
