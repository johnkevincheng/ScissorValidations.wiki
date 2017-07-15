Now for client-side validations. **Scissors Validation Framework** acknowledges that client-side validations can have many strategies, be it custom Javascript validations or other established frameworks like BootStrap Validations. Due to this, it is normally advisable to implement one's own implementor, which implements the `IValidationImplementor` interface. For simplicity, let us use a built-in implementor already in the framework named `BootstrapValidationImplementor`, found in the `ScissorValidations.ValidationImplementors` namespace. This implementor uses simple validation configurations based on the BootStrap Validation library.

To wire up the page input controls with the required attributes to work with BootStrap Validations, we use the function `InitializeClientValidators()`, which accepts another `fieldMapping` variable, but using a slightly different Dictionary definition. Additionally, generic types need to be defined for the data class type containing the validator attributes we need, as well as an implementor class like `BootstrapValidationImplementor`.

    protected void Page_Load(object sender, EventArgs e)
    {
        var fieldMappings = new Dictionary<String, Object>
            {
                {"FirstName", firstNameInput},
                {"MiddleName", middleNameInput},
                {"LastName", lastNameInput},
                {"Email", emailInput},
                {"DateEmployed", employmentDateInput},
                {"YearsExperience", yearsExperienceInput},
                {"Rating", ratingInput}
            };
        ScissorValidations.Validator.InitializeClientValidators<Employee, BootstrapValidationImplementor>(fieldMappings);
    }

Similar to the `fieldMappings` on the server-side validation, the client-side requires mapping the data class properties to their corresponding page input control, but is simpler as it only requires the property name and the target control instance.

    <div class="form-group row">
        <label for="MainContent_firstNameInput" class="col-md-2 control-label">First Name</label>
        <div class="col-md-4">
            <input name="ctl00$MainContent$firstNameInput" type="text" id="MainContent_firstNameInput" class="form-control" />
        </div>
    </div>


    <div class="form-group row">
        <label for="MainContent_firstNameInput" class="col-md-2 control-label">First Name</label>
        <div class="col-md-4">
            <input name="ctl00$MainContent$firstNameInput" type="text" id="MainContent_firstNameInput" class="form-control" minlength="5" maxlength="50" required="required" data-error="test message" />
        </div>
    </div>

Shown in the top half is the plain BootStrap-designed row for the FirstName field. This is how a field would typically look like before the client-side validators are added. After the `InitializeClientValidators()` function has been called and the FirstName field has been found to contain a validator attribute, then the framework uses the provided implementor class to decorate the input tag with the necessary HTML attributes as required by BootStrap Validations library. The bottom half in the snippet above shows the new attributes added to the input tag with the rules for this field's validations.

Below is how the client-side validations kicks in with the attributes applied.

![](https://github.com/johnkevincheng/SupportFiles/blob/master/ScissorValidationsWikiFiles/clientsidevalidationsresult.PNG?raw=true)

### Setting Default Implementor

If using only one validation strategy, having to define the implementor every time can be cumbersome, as well as difficult to update in the future should there be a need to switch to a different strategy. To use a default implementor to use, set it via the static setting `ScissorValidations.Validator.Settings.DefaultImplementor` property.

    Validator.Settings.DefaultImplementor = new BootstrapValidationImplementor();

Once we've set the default implementor to use, calling the validator initialization becomes simpler by omitting the implementor class. We can still provide custom implementors anytime we need it, which shall ignore the default we've defined via the global setting.

    ScissorValidations.Validator.InitializeClientValidators<Employee>(fieldMappings);

versus

    ScissorValidations.Validator.InitializeClientValidators<Employee, BootstrapValidationImplementor>(fieldMappings);

This global setting can be configured in the global.asax for ASP.NET projects.

[Previous: Server-Side Validations](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Framework:-Server-Side-Validations)

[Next: Custom Implementors](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Framework:-Custom-Implementors)