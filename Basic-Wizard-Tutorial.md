This is a walk through of a creating a basic Wizard using WizarDroid.NET.  The sample code for this Tutorial is available within the WizarDroid.NET-sample.

###Creating a Basic Wizard####
For this tutorial we will be using Visual Studio 2013. You can replicate this using Xamarin Studio as well.

1. Fire up Visual Studio and create a  new Blank App(Android) and call it BasicWizardTest.

2. Open the nuget package manager console and install the WizarDroid.NET dependency.

   `PM> install-package WizarDroid.NET`

   This will add the latest version of WizarDroid.NET and also pull in the Xamarin.Androind.Support.v4 dependency
   
3. Next we will add two screens which will form the two steps in our wizard.  Later we will put together these Steps in to a flow.
For the sake of simplicity the two screens will share a common layout file (called tutorial_steps_layout.axml). You may of-course have different layouts for each step.

	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:orientation="vertical"
              android:layout_width="match_parent"
              android:layout_height="match_parent">
	<TextView
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:id="@+id/textView"
            android:layout_marginTop="10dp"
            android:textSize="20dp"/>
    </LinearLayout>

4.  To the project add a new class derived from WizardStep, call it "TutorialStep1". Override the OnCreateView to inflate the tutorial_steps_layout and initial the TextView

        public class TutorialStep1 : WizardStep
        {
            public override View OnCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)
            {
                var v = inflater.Inflate(Resource.Layout.tutorial_steps_layout, container, false);
                TextView tv = (TextView)v.FindViewById(Resource.Id.textView);
                tv.Text = "This is an example of Step 1 in the wizard. Press the Next " +
                            "button to proceed to the next step. Hit the back button to go back to the calling activity.";

                return v;
            }
        }

5. Repeat the process for the second step: add a another class call it TutorialStep2

        public class TutorialStep2 : WizardStep
        {
            public override View OnCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState)
            {
                var v = inflater.Inflate(Resource.Layout.tutorial_steps_layout, container, false);
                TextView tv = (TextView)v.FindViewById(Resource.Id.textView);
                tv.Text = "This is an example of Step 2 and also the last step in this wizard. " +
                    "By pressing Finish you will conclude this wizard and go back to the main activity." +
                    "Hit the back button to go back to the previous step.";

                return v;
            }
        }


6.  Next we will tie these steps together into a Wizard Flow and assign a parent layout.  For the layout we will use the built in BasicWizardLayout.
 * Add a new class called TutorialWizard derived from BasicWizardLayout
 * Override the OnSetup method to hook up our wizard with the steps we created earlier.
 * Hook up the WizardCompleted event to handle the completion of the wizard



            public class TutorialWizard : BasicWizardLayout
            {
                public TutorialWizard()
                {
                    WizardCompleted += OnWizardComplete;
                }

                void OnWizardComplete()
                {
                    this.Activity.Finish(); //When wizard completes, just close this activity
                }

                public override WizardFlow OnSetup()
                {
                    NextButtonText = "Advance";
                    BackButtonText = "Back";
                    FinishButtonText = "Finalize";

                    return new WizardFlow.Builder()
                                                .AddStep(new TutorialStep1())
                                                .AddStep(new TutorialStep2())
                                                .Create();
                }
            }

7. Now modify the Main project layout file (Main.axml) and add in a Framelayout and a child Fragment.  This fragment will host our wizard steps and wizard navigation controls (defined within the BasicLayout)

        <?xml version="1.0" encoding="utf-8"?>
        <FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
            android:orientation="vertical"
            android:layout_width="fill_parent"
            android:layout_height="fill_parent">
          <fragment
              android:id="@+id/tutorial_wizard_fragment"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:name="BasicWizardTest.TutorialWizard" />
        </FrameLayout>

Note the android:name ties this layout to our TutorialWizardClass that we had defined earlier.

8. Open the MainActivity.cs file and remove the MyButton code. Make sure to set the base class to v4 FragmentActivity as well

            [Activity(Label = "TutorialWizard", MainLauncher = true, Icon = "@drawable/icon")]
            public class MainActivity : Android.Support.V4.App.FragmentActivity
            {
                protected override void OnCreate(Bundle bundle)
                {
                    base.OnCreate(bundle);

                    // Set our view from the "main" layout resource
                    SetContentView(Resource.Layout.Main);

                }
            }

And that's it. Compile and run.

###Screenshots###

#####Step 1 #####
![Step 1](images/TutorialStep1.png)

#####Step 2 #####
![Step 2](images/TutorialStep2.png)
