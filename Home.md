# wiki

## JSONファイル

フォーマットは以下の通り
```
{
  "create_date" : "yyyyMMdd",
  "tables": [
    {
      "table_name": "hogehoge",
      "table_logical_name": "hogehoge",
      "columns": [
        {
          "physical_name": "AAA",
          "logical_name": "カラムA"
        },
        {
          "physical_name": "ZZZ",
          "logical_name": "カラムZ"
        }
      ]
    },
    {
      "table_name": "hogehoge",
      "table_logical_name": "hogehoge",
      "columns": [
        {
          "physical_name": "AAA",
          "logical_name": "カラムA"
        },
        {
          "physical_name": "ZZZ",
          "logical_name": "カラムZ"
        }
      ]
    }
  ]
}

```