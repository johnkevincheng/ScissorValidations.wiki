First, let's check the server-side validations. Best practice is to validate on the server no matter how well our client-side validations are written, as client-side validations is dependent on so many variables. To validate the inputs, we call the function `ScissorValidations.Validator.Validate()`, which accepts an instance of the `Employee` class (can be a new or existing instance) and the mapping definition `Dictionary<String, Validator.FieldMap>`.

	protected void submitButton_Click(object sender, EventArgs e)
	{
		errorsList.DataSource = null;
		errorsList.DataBind();

		var p = new Employee();

		var fieldMappings = new Dictionary<String, Validator.FieldMap>
			{
				{"FirstName", new Validator.FieldMap(firstNameInput, firstNameInput.Text)},
				{"MiddleName", new Validator.FieldMap(middleNameInput, middleNameInput.Text)},
				{"LastName", new Validator.FieldMap(lastNameInput, lastNameInput.Text)},
				{"Email", new Validator.FieldMap(emailInput, emailInput.Text)},
				{"DateEmployed", new Validator.FieldMap(employmentDateInput, employmentDateInput.Text)},
				{"YearsExperience", new Validator.FieldMap(yearsExperienceInput, yearsExperienceInput.Text)},
				{"Rating", new Validator.FieldMap(ratingInput, ratingInput.Text)}
			};

		var validation = ScissorValidations.Validator.Validate(p, fieldMappings);

		if (validation.Failed)
		{
			errorsList.DataSource = validation.Findings;
			errorsList.DataBind();
		}

		var j = validation.Findings.Count;
	}

The `fieldMapping` variable defines how the class properties map to the page controls. Each element in the map holds the name of the property, and the FieldMap, which holds the page control as well as its value to be validated. The `Validate()` function returns all validation results found, which can be used as a data source for a repeater control, for example. If none are returned, then it means that the inputs passed validation based on the defined rules, and can now be safely saved.

Below is how the validation results appear in the Repeater control.

![](https://github.com/johnkevincheng/SupportFiles/blob/master/ScissorValidationsWikiFiles/serversidevalidationsresult.PNG?raw=true)

### Getting Validated Data

As a shortcut, it is also possible to let the `Validate()` function auto-assign the validated values directly into the data class instance that was passed. This is to minimize the need to assign and perform any casting needed which were already done internally during the validation process. Note that this only passes any values deemed valid by the validation process. To enable this functionality, set the global setting `ScissorValidations.Validator.Settings.CopyValuesOnValidate` to true. For ASP.NET, this can be set during the `ApplicationStart()` event in global.asax as below.

	public class Global : System.Web.HttpApplication
	{
		void Application_Start(object sender, EventArgs e)
		{
		// Code that runs on application startup

		ScissorValidations.Validator.Settings.CopyValuesOnValidate = true;
		}
	}


[Previous: Setting Up the Page](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Framework:-Setting-Up-the-Page)

[Next: Client-Side Validations](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Framework:-Client-Side-Validations)