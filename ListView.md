## How to set cell color
- We can set certain cell color by set `BackColor` of `SubItems[i]` of `ListViewItem`
- and you have to set `false` to `UseItemStyleForSubItems` of `ListViewItem`
```
                items[i] = new ListViewItem(row);
                items[i].SubItems[1].BackColor = taskList[i].Progress switch
                {
                    TaskProgress.TODO => Color.White,
                    TaskProgress.IN_PROGRESS => Color.Yellow,
                    TaskProgress.DONE => Color.Green,
                    _ => throw new Exception("wrong TaskProgress was input")
                };
                items[i].UseItemStyleForSubItems = false;
```