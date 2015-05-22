# Getting Started

### 1. Get your API Keys
You'll need to grab some API keys from api.imgur.com (go register and you'll get some for free!).  Once you have both your **ClientID **and your **ClientSecret **in hand, you're ready to go get started.

### 2. Import the project into your Visual Studio Solution
Choose your solution, and hit "import existing project".  Add the csproj file ImgShare.Data.
![](http://i.imgur.com/tPTi7Vy.png)

### 3. Modify your App Initialization code
In your Windows Store app, open app.xaml.cs.  Add some code to App() - this code executes whenever your app is started up.  It's safest to declare your API keys here so that they're always available when you need to make calls into the API, but you can do it elsewhere.

```
        public App()
        {
            this.InitializeComponent();
            this.Suspending += OnSuspending;

            this.InitializeImgurAPISource();
        }

        private void InitializeImgurAPISource()
        {
            ImgurApiSource.Instance.ClientID = <YOUR ID>;
            ImgurApiSource.Instance.ClientSecret = <YOUR SECRET>;
            ImgurApiSource.Instance.UseType = ImgurEndpointUseType.free;
        }
```

You're ready to start using the API!
