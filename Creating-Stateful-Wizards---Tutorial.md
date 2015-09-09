###Summary###
In this tutorial we will look at how the automatic state propagation works within WizarDroid.NET.  We will also look at how to configure a step as "Required".  

The workflow here is pretty similar to the BasicWizardlayout.  We will use Visual Studio for this tutorial, but the concepts apply if are using Xamarin Studio as well.

The sample code is available within the [WizarDroid.NET-sample](https://github.com/walkingtree/WizarDroid.Net/tree/master/WizarDroid.NET-Sample) project.

###Steps###
**1** Fire up Visual Studio and create a new Blank Xamarin Android project called FormsActivity.

**2** Open the nuget package manager console and install the WizarDroid.NET dependency:

`PM> install-package WizarDroid.NET`

This will add the latest version of WizarDroid.NET and also pull in the Xamarin.Android.Support.v4 dependency

**3**  We will now add the three steps that will make up the wizard in this tutorial.  

In Step One we will capture the user's first and last names.  Create a layout file with two EditText fields corresponding to the first and last names.

Next, create a new class derived from WizardStep and add two public fields tagged with WizardState attribute. These fields represent the state that we want to persist between steps and capture once the wizard completes.

        public class FormStep1 : WizardStep
        {
            [WizardState]
            public string FirstName;

            [WizardState]
            public string LastName;

            private EditText firstNameEt;
            private EditText lastNameEt;

            public override Android.Views.View OnCreateView(Android.Views.LayoutInflater inflater, Android.Views.ViewGroup container, Android.OS.Bundle savedInstanceState)
            {
                var view = inflater.Inflate(Resource.Layout.form_step_1, container, false);

                this.StepExited += OnStepExited;

                firstNameEt = view.FindViewById<EditText>(Resource.Id.firstnameField);
                lastNameEt = view.FindViewById<EditText>(Resource.Id.lastnameField);

                firstNameEt.Text = FirstName;
                lastNameEt.Text = LastName;

                return view;
            }

            private void OnStepExited(StepExitCode exitCode)
            {
                if (exitCode == StepExitCode.ExitNext)
                    BindDataFields();
            }

            void BindDataFields()
            {
                FirstName = firstNameEt.Text;
                LastName = lastNameEt.Text;
            }
        }

Notice how we handle the StepExited event to save the user input into the Wizard fields.

**4** We are going to mark the Step 2 as required step.  We will require the user to mark a check box before they can advance to step 3. Define a layout with a CheckBox field.  

Next create a new class called FormStep2 derived from WizardStep

        public class FormStep2 : WizardStep
        {
            public override View OnCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)
            {
                var view = inflater.Inflate(Resource.Layout.form_step_2, container, false);
                var checkBox = view.FindViewById<CheckBox>(Resource.Id.sample_form2_checkbox);
                checkBox.CheckedChange += checkBox_CheckedChange;

                return view;
            }


            void checkBox_CheckedChange(object sender, CompoundButton.CheckedChangeEventArgs e)
            {
                if (e.IsChecked)
                    NotifyCompleted();
                else
                    NotifyIncomplete();
            }
        }

Once the user marks the checkbox, we notify the framework that the user has completed the required action by calling the NotifyCompleted method. This allows the user to advance to the next step.  WizarDroid.NET automatically enables the forward controls.

**5**  In the final step we show the first and last names captured in step 1.

            public class FormStep3 : WizardStep
            {
                [WizardState]
                public string FirstName;
                [WizardState]
                public string LastName;

                public override View OnCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)
                {
                    var view = inflater.Inflate(Resource.Layout.form_step_summary, container, false);
                    var firstNameText = view.FindViewById<TextView>(Resource.Id.firstname);
                    var lastNameText = view.FindViewById<TextView>(Resource.Id.lastname);

                    firstNameText.Text = FirstName;
                    lastNameText.Text = LastName;

                    return view;
                }
            }

When the step loads the First and last name fields automatically contain the state from step1. So all we need to do is bind these values to the two text fields in Step3 layout file.


***6*** Finally we bring these steps together by creating a new class called FormWizard derived from BasicWizardLayout.

            public class FormWizard : BasicWizardLayout
            {
                [WizardState]
                public string FirstName = "Walking";

                [WizardState]
                public string LastName = "Tree";

                public FormWizard()
                {
                    WizardCompleted += OnWizardComplete;
                }

                public override WizardFlow OnSetup()
                {
                    NextButtonText = "Advance";  //Customize the text on the wizard buttons
                    BackButtonText = "Return";
                    FinishButtonText = "Finalize";

                    return new NET.WizardFlow.Builder()
                                             .AddStep(new FormStep1())
                                             .AddStep(new FormStep2(), true /*isRequired*/) //Mark this step as 'required', preventing the user from advancing to the next step until a certain action is taken to mark this step as completed by calling WizardStep#notifyCompleted() from the step.
                                             .AddStep(new FormStep3())
                                             .Create();
                }

                void OnWizardComplete()
                {
                    Android.Util.Log.Info("FormWizard", string.Format("The full name is {0} {1}", FirstName, LastName)); //... Access context variables here before terminating the wizard

                    Activity.Finish(); //Store the data in the DB or pass it back to the calling activity
                }
            }

Notice FormStep2 constructor sets the step as required.   Also we handle the WizardCompletion event and log the final user input.

***7***  As in the Basic Wizard Tutorial, wire up the wizard into the main activity and run the project.

### Screenshots ###

***Step1***
![Step 1](images/FormWizardStart.png)

***Step2***  Waiting for the user to check the box before allowing them to proceed further
![Step 2](images/FormWizardRequiredStep.png)

***Step2***  Forward progress controls enabled once the checkbox is checked
![Step 2](images/FormWizardChecked.png)

***Step3***  
![Step 3](images/FormWizardFinalize.png)
