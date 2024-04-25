## SSIS Component

#### Using Script Component to combine all rows by delimiter
<details>
<summary>Combine Rows using Delimiter</summary>

```csharp
public class ScriptMain: UserComponent
{
// declare variables
bool initialRow = true;
string mymsg = "";


public override void Input0_ProcessInput(Input0Buffer Buffer)
{
  while(Buffer.NewRow())
 {
  Input0ProcessInputRow(Buffer)
  initialRow = false;
 }
 if(Buffer.NextRow())
  {
    Output0Buffer.msg = mymsg;
  }
}

public override void Input0_ProcessInputRow(Input0Buffer Row)
{
  if(initialRow)
  {
    Output0Buffer.AddRow();
    mymsg = Row.Msg;
   }
  else{
    mymsg = mymsg + ("$"+Row.Msg);
  }
}
}

```
web link for the above example: https://microsoft-ssis.blogspot.com/2012/10/creating-comma-separated-list-of.html
</details>