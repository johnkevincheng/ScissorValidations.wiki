In case the built-in implementor is not exactly right to your needs, or you are using a totally different client-side validation strategies, you may use your own implementor by implementing the `IValidationImplementor` interface. The snippet below shows the contents of the `BootstrapValidationImplementor` class, which you may base your own off of (each function handles the insertion of required attributes depending on their validator types).

	public class BootstrapValidationImplementor : IValidationImplementor
	{
		public void AttachValidators(StringValidatorAttribute validator, WebControl control)
		{
			control.Attributes.Add("minlength", validator.MinSize.ToString(CultureInfo.InvariantCulture));
			control.Attributes.Add("maxlength", validator.MaxSize.ToString(CultureInfo.InvariantCulture));

			if (validator.IsRequired)
				control.Attributes.Add("required", "required");

			control.Attributes.Add("data-error", "test message");
		}

		public void AttachValidators(DateValidatorAttribute validator, WebControl control)
		{
			control.Attributes.Add("type", "date");

			if (validator.IsRequired)
				control.Attributes.Add("required", "required");

			control.Attributes.Add("max", validator.MaximumDate.ToString(CultureInfo.InvariantCulture));
			control.Attributes.Add("min", validator.MinimumDate.ToString(CultureInfo.InvariantCulture));

			if (!validator.AllowFutureDate && validator.MaximumDate > DateTime.UtcNow)
				control.Attributes.Add("max", DateTime.Now.Date.ToString(CultureInfo.InvariantCulture));

			control.Attributes.Add("data-error", "test message");
		}

		public void AttachValidators(IntValidatorAttribute validator, WebControl control)
		{
			control.Attributes.Add("type", "number");

			control.Attributes.Add("min", validator.MinValue.ToString(CultureInfo.InvariantCulture));
			control.Attributes.Add("max", validator.MaxValue.ToString(CultureInfo.InvariantCulture));

			if (validator.IsRequired)
				control.Attributes.Add("required", "required");

			control.Attributes.Add("data-error", "test message");
		}

		public void AttachValidators(DoubleValidatorAttribute validator, WebControl control)
		{
			control.Attributes.Add("type", "number");

			control.Attributes.Add("step", Convert.ToString(1.0 / Math.Pow(10.0, validator.Decimals)));

			control.Attributes.Add("min", validator.MinValue.ToString(CultureInfo.InvariantCulture));
			control.Attributes.Add("max", validator.MaxValue.ToString(CultureInfo.InvariantCulture));

			if (validator.IsRequired)
				control.Attributes.Add("required", "required");

			control.Attributes.Add("data-error", "test message");
		}

		public void AttachValidators(EmailValidatorAttribute validator, WebControl control)
		{
			control.Attributes.Add("type", "email");

			control.Attributes.Add("minlength", validator.MinSize.ToString(CultureInfo.InvariantCulture));
			control.Attributes.Add("maxlength", validator.MaxSize.ToString(CultureInfo.InvariantCulture));

			if (validator.IsRequired)
				control.Attributes.Add("required", "required");

			control.Attributes.Add("data-error", "test message");
		}
	}

You may base your custom implementors from this example, doing whatever is needed for each type of validation attribute.

[Previous: Client-Side Validations](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Framework:-Client-Side-Validations)