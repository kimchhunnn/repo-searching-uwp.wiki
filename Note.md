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
