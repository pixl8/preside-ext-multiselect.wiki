# Install the Preside extension (Static)
1. Add extensions folder
1. Install the submodule: git submodule add -b stable https://github.com/pixl8/preside-ext-multiselect.git static/extensions/preside-ext-multiselect
1. Within Application.cfc, add this line sticker.addBundle( "/extensions/preside-ext-multiselect/assets", "/extensions/preside-ext-multiselect/assets" ); after the line sticker.addBundle( "/assets", "/assets" );
1. Anywhere within .cfm file that uses multiple select field, define this at the top of the file: sticker.include( "ext-custom-chosen" );

# Install the Preside extension (Web)
1. Install and enable the extension

## Ajax filtering setup
### Sample usage for form field xml definition

    <field name="parent_field_name" control="multiSelect" object="parent_db_object" filterChildId="related_child_select_field_name" ajax="/formcontrols/MultiSelect/refreshChildOptions/" extraClass="select-filter-by"/>
   
    <field name="related_child_select_field_name"  control="multiSelect" object="child_db_object" filterBy="db_field_link_to_parent" objectFilters="activeOnly" />

### Form attributes definition
| Attribute name  | Value  | Usage  |
|---|---|---|
| control  | multiSelect  |  |
| object  | Variable: DB object name |   |
| filterChildId  |   | Required for parent field. This could be a list of child field names  |
| ajax | /formcontrols/MultiSelect/refreshChildOptions/ | Ajax URL to post to |
| extraClass | select-filter-by | Required for parent field. |
| filterBy | Variable: FK within child DB object  | Required for child field. FK within the child DB object that links to the parent table |