# Ajax filtering setup
## Sample usage for form field xml definition

    <field name="parent_field_name" control="multiSelect" object="parent_db_object" filterChildId="related_child_select_field_name" ajax="/formcontrols/MultiSelect/refreshChildOptions/" extraClass="select-filter-by"/>
   
    <field name="related_child_select_field_name"  control="multiSelect" object="child_db_object" filterBy="db_field_link_to_parent" objectFilters="activeOnly" />

## Form attributes definition
* control - _multiSelect_
* object - DB object name
* filterChildId	- Required for parent field. This could be a list of child field names
* ajax	- _/formcontrols/MultiSelect/refreshChildOptions/_	Ajax URL to post to
* extraClass	_select-filter-by_	Required for parent field.
* filterBy - Required for child field. This will be the DB field name within child DB object that is linked to the parent