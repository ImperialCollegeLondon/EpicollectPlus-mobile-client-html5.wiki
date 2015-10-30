some inputs can be wrapped in a group tag with some limitations:

* at least 2 inputs in a group (input must be an array when parsing), and no primary key fields can be wrapped in a group
* no groups in branches
* no jumps for groups, ad also you cannot jump to a group directly, only to a field just before the group
* no validation


```
<?xml version="1.0" encoding="utf-8"?>

<ecml version="1">
    <model>
        <submission id="group1" projectName="group1" allowDownloadEdits="false" versionNumber="2.1"/>
        <uploadToServer>http://localhost/dev/epicollectplus-dev/group1/upload</uploadToServer>
        <downloadFromServer>http://localhost/dev/epicollectplus-dev/group1/download</downloadFromServer>
    </model>

    <form num="1" name="topform" key="topform_key" main="true">
        <input ref="topform_key" required="true" display="false" genkey="true">
            <label>Unique ID</label>
        </input>
        <input ref="ecplus_topform_ctrl2" title="true">
            <label>Name</label>
        </input>
        <input ref="ecplus_topform_ctrl3">
            <label>Surname</label>
        </input>
        <!-- the group ref it the first input ref belonging to a group with the suffix _group
 The group ref below is done manually, using the ref of the latest input with a group tag and adding _group. This gives uniqueness -->
        <!-- label will be the title/header for the group, let's keep it label for consistency with legacy code-->
        <group ref="ecplus_topform_ctrl5_group" label="My awesome group">

            <input ref="ecplus_topform_ctrl5">
            </input>
            <input ref="ecplus_topform_ctrl4">
                <label>Postcode</label>
            </input>
            <input ref="ecplus_topform_ctrl6">
                <label>Country</label>
            </input>
        </group>
    </form>
</ecml>
```