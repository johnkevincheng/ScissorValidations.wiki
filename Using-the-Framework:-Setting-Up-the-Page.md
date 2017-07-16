# Setting Up the ASP.NET Web Page
On the web page where we receive input for Employee details, place textboxes for each of the Employee fields. Place a button to trigger the validation on postback. Additionally, we add a Repeater control to display any validation errors found. We use BootStrap framework for the design.

![](https://raw.githubusercontent.com/johnkevincheng/SupportFiles/master/ScissorValidationsWikiFiles/samplepage.PNG)

The HTML should look like this:

    <h2>
        Scissors Validation Library</h2>
    <div class="form-group row">
        <label for="<%= firstNameInput.ClientID %>" class="col-md-2 control-label">
            First Name</label>
        <div class="col-md-4">
            <asp:TextBox ID="firstNameInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= middleNameInput.ClientID %>" class="col-md-2 control-label">
            Middle Name</label>
        <div class="col-md-4">
            <asp:TextBox ID="middleNameInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= lastNameInput.ClientID %>" class="col-md-2 control-label">
            Last Name</label>
        <div class="col-md-4">
            <asp:TextBox ID="lastNameInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= emailInput.ClientID %>" class="col-md-2 control-label">
            Email</label>
        <div class="col-md-4">
            <asp:TextBox ID="emailInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= yearsExperienceInput.ClientID %>" class="col-md-2 control-label">
            Years of Experience</label>
        <div class="col-md-4">
            <asp:TextBox ID="yearsExperienceInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= ratingInput.ClientID %>" class="col-md-2 control-label">
            Rating</label>
        <div class="col-md-4">
            <asp:TextBox ID="ratingInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="form-group row">
        <label for="<%= employmentDateInput.ClientID %>" class="col-md-2 control-label">
            Date of Employment</label>
        <div class="col-md-4">
            <asp:TextBox ID="employmentDateInput" runat="server" CssClass="form-control" />
        </div>
    </div>
    <div class="row">
        <asp:Repeater ID="errorsList" runat="server">
            <HeaderTemplate>
                <ul>
            </HeaderTemplate>
            <ItemTemplate>
                <li>
                    <%# Eval("Message") %></li>
            </ItemTemplate>
            <FooterTemplate>
                </ul>
            </FooterTemplate>
        </asp:Repeater>
    </div>
    <div class="form-group">
        <div class="col-sm-offset-2 col-sm-10">
            <asp:Button ID="submitButton" runat="server" Text="Submit" CssClass="btn btn-default"
                OnClick="submitButton_Click" />
        </div>
    </div>

[Previous: Defining the Validation Rules](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Library:-Defining-the-Validation-Rules)

[Next: Server-Side Validations](https://github.com/johnkevincheng/ScissorValidations/wiki/Using-the-Library:-Server-Side-Validations)