How to style listView's Item
```
<ListView.ItemContainerStyle>
  <Style TargetType="ListViewItem">
    <Setter Property="HorizontalContentAlignment" Value="Stretch" /> <!-- Set ListView item to width 100% --!>
    <Setter Property="IsHitTestVisible" Value="false"/> <!-- Set ListView item to not clickable --!>
  </Style>
</ListView.ItemContainerStyle>
```