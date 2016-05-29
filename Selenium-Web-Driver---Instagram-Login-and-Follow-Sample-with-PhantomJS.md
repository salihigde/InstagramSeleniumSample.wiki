This is a basic sample written with C# for you guys to see how does Selenium Web Driver and PhantomJS works.

Basically the project uses PhantomJS and WebDriver to Login to Instagram and Follow an account which you guys have provided.

Here is the place which must be modified before starting the console application.

            var insta = new SeleniumInstagram<PhantomJSDriver>("YOUR_INSTAGRAM_USER_NAME","YOUR_INSTAGRAM_PASSWORD");
            insta.Login();
            System.Threading.Thread.Sleep(5000);
            var result = insta.FollowUser("INSTAGRAM_USER_TO_FOLLOW");
            Console.WriteLine(result);
            Console.ReadLine();