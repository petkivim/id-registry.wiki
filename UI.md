Under the ```/views/classname/``` directory there are number of files. There is almost always a file called view.html.php. It is called the view file, but there can be more than one depending on the type of output to produce. It has a specific naming convention, view.output_type.php, where the output type can be html, feed, pdf, raw or error. What this means is when HTML output for this particular view is wanted, the view.html.php file is used. When the RSS output is wanted, the view.feed.php file is used. This feature is used when publication Marc21 [preview](https://github.com/petkivim/id-registry/blob/master/src/monograph-publishers/com_isbnregistry/admin/views/publication/view.preview.php) is showed and when Marc21 file is [downloaded](https://github.com/petkivim/id-registry/blob/master/src/monograph-publishers/com_isbnregistry/admin/views/publication/view.raw.php). Therefore, the publication has three view files: ```view.html.php```, ```view.preview.php``` and ```view.raw.php```. When accessing the page the format can be specified using ```format``` URL parameter, e.g. ```format=preview```, ```format=raw```.

```
https://{SITE}/administrator/index.php?option=com_isbnregistry&view=publication&layout=edit&id=84&format=preview
```

### Fields

The fields of the backend forms are defined in XML files located in ```com_xxxx/admin/models/forms``` folder, e.g. ISBN/ISMN registry [forms](https://github.com/petkivim/id-registry/tree/master/src/monograph-publishers/com_isbnregistry/admin/models/forms). Most of the fields are standard Joomla field types, but in addition there are some custom fields that are located in ```com_xxxx/admin/models/fields``` folder. Field validation is implemented using Joomla's front end validation framework. Validation rules are defined using jQuery and ```js``` files containing the rules are located in the ```com_xxxx/admin/scripts``` folder. For example:

Definition of publisher's ```official_name``` field in ```com_xxxx/admin/models/forms/publisher.xml``` file.

```
<field
    name="official_name"
    type="text"
    label="COM_ISBNREGISTRY_PUBLISHER_FIELD_OFFICIAL_NAME_LABEL"
    description="COM_ISBNREGISTRY_PUBLISHER_FIELD_OFFICIAL_NAME_DESC"
    size="20"
    class="inputbox validate-officialname"
    default=""
    required="true"
/>
```

Validation rules for the field in ```com_xxxx/admin/scripts/publisher_validators.js``` file.

```
jQuery(document).ready(function () {
    document.formvalidator.setHandler("officialname", function (value) {
        regex = /^.{1,100}$/;
        return regex.test(value);
    });
});
```

Embedded ```iframe```s and popup windows are also heavily used in the UI. Popup windows are implemented using Joomla's own popup system. 