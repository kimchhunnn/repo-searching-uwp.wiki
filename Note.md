How to style listView's Item
```
<ListView.ItemContainerStyle>
  <Style TargetType="ListViewItem">
    <Setter Property="HorizontalContentAlignment" Value="Stretch" /> <!-- Set ListView item to width 100% --!>
    <Setter Property="IsHitTestVisible" Value="false"/> <!-- Set ListView item to not clickable --!>
  </Style>
</ListView.ItemContainerStyle>
```


How to make inline-style
```
<RichTextBlock>
  <Paragraph>
    <InlineUIContainer>
      <Image Source="Assets/star.png" Height="15" Width="15"/>
    </InlineUIContainer>
    <InlineUIContainer>
      <TextBlock Text="{x:Bind Stargazers}" />
    </InlineUIContainer>
  </Paragraph>
</RichTextBlock>
```

Example Horizontal StackPanel
```
<StackPanel Orientation="Horizontal">
                <Image Source="Assets/icon-search.svg" Margin="15,0,15,0" Width="15" Height="15" HorizontalAlignment="Left" VerticalAlignment="Center" />
                <TextBox 
                    Text=""
                    Margin="3 0 0 0"
                    BorderThickness="0"
                    PlaceholderText="Enter a keyword here ... "
                    Width="1139" Height="46"
                    Background="#EFEFEF"
                    Foreground="Black"
                    PlaceholderForeground="#707070"
                    Padding="15,10,10,10"
                    FontSize="16"
                    VerticalContentAlignment="Center"
                    TextWrapping="Wrap">
                </TextBox>
            </StackPanel>
```

TextBox Resources
[microsoft-ui-xaml/dev/CommonStyles/](https://github.com/microsoft/microsoft-ui-xaml/tree/main/dev/CommonStyles)
```
<TextBox.Resources>
  <SolidColorBrush x:Key="TextControlBackgroundFocused" Color="Transparent"/>
  <SolidColorBrush x:Key="TextControlForegroundFocused" Color="Transparent"/>
  <SolidColorBrush x:Key="TextControlBorderBrushFocused" Color="Transparent"/>
  <SolidColorBrush x:Key="TextControlBackgroundPointerOver" Color="Transparent"/>
</TextBox.Resources>
```

Debug (print)
```
using System.Diagnostics; // Import System.Diagnostics


Debug.WriteLine("Hello world"); / /How to print

=> Run the app

=> Open Immediate Window to see the output 
Debug -> Window -> Immediate or Crtl + Alt + i
```

Repository search response sample in string
```
string jsonSample = "{\"total_count\": 1, \"incomplete_results\": false, \"items\": [{\"full_name\": \"hackudown/Hackudown\", \"html_url\": \"https://github.com/hackudown/Hackudown\", \"description\": \"123123123123123123123123\", \"stargazers_count\": 0, \"language\": \"JavaScript\"}]}";
```

Send HttpRequest
```
//Create an HTTP client object
            Windows.Web.Http.HttpClient httpClient = new Windows.Web.Http.HttpClient();

            //Add a user-agent header to the GET request. 
            var headers = httpClient.DefaultRequestHeaders;

            //The safe way to add a header value is to use the TryParseAdd method and verify the return value is true,
            //especially if the header value is coming from user input.
            string header = "ie";
            if (!headers.UserAgent.TryParseAdd(header))
            {
                throw new Exception("Invalid header value: " + header);
            }

            header = "Mozilla/5.0 (compatible; MSIE 10.0; Windows NT 6.2; WOW64; Trident/6.0)";
            if (!headers.UserAgent.TryParseAdd(header))
            {
                throw new Exception("Invalid header value: " + header);
            }

            Uri requestUri = new Uri("https://api.github.com/search/repositories?q=" + this.Keyword.Text);

            //Send the GET request asynchronously and retrieve the response as a string.
            Windows.Web.Http.HttpResponseMessage httpResponse = new Windows.Web.Http.HttpResponseMessage();
            string httpResponseBody = "";

            try
            {
                //Send the GET request
                httpResponse = await httpClient.GetAsync(requestUri);
                httpResponse.EnsureSuccessStatusCode();
                httpResponseBody = await httpResponse.Content.ReadAsStringAsync();

                Result result = Newtonsoft.Json.JsonConvert.DeserializeObject<Result>(httpResponseBody);

                this.ResultMsg.Text = result.items.Count() + " Results";
                this.ResultList.ItemsSource = result.items;

            }
            catch (Exception ex)
            {
                httpResponseBody = "Error: " + ex.HResult.ToString("X") + " Message: " + ex.Message;
            }
```

C# Naming convention
Ref: [C# Naming Convention](https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md)
```
public class Result
    {
        [JsonProperty("total_count")] // Add JsonProperty Class to define TotalCount proptery in JSON format
        public int TotalCount { get; set; } // follow naming convention (PascalCase)

        [JsonProperty("items")]
        public Repo[] Items { get; set; }
    }
```
