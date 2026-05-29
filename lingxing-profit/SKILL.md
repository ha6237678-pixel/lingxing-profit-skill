---
name: lingxing-profit
description: Query the local Lingxing settlement profit project by operator name, operator group, and flexible date input. Use when the user asks for 领星结算利润, 运营利润, 某运营或某组在某日期范围的结算利润, or needs dates like 26年3.21 normalized before running 领星结算利润.py with 领星数据库.xlsx.
---

# Lingxing Profit

## Workflow

Use this skill inside the project root `C:\Users\Administrator\Desktop\领星结算利润`.

1. Parse the user's request into:
   - `--name` for an operator name, partial operator name, or store principal.
   - `--group` for an operator group, such as 第一组、第二组、第三组、第四组, or another group name present in the local database.
   - `--start` and `--end` for the requested date range.
2. Accept flexible date forms. The script normalizes examples like `2026-05-26`, `26年3.21`, `2026/3/21`, `3.21`, and `3月21日` into `YYYY-MM-DD`.
3. Run `领星结算利润.py`; it reads `领星数据库.xlsx` `Sheet1` and matches columns for operator/group/principal information.
4. Return the terminal result to the user, including the normalized date range, matched operators, and the final summary table.

## Commands

Query one operator:

```powershell
python "领星结算利润.py" --name "张三" --start "26年3.21" --end "2026-05-26"
```

Query one group:

```powershell
python "领星结算利润.py" --group "第一组" --start "3.21" --end "3.31"
```

Query all operators for a date range by omitting `--name` and `--group`:

```powershell
python "领星结算利润.py" --start "2026-05-01" --end "2026-05-20"
```

## Notes

- If the user provides both name and group, use both filters together.
- If no operator or group matches, show the script's available list from `领星数据库.xlsx`.
- The script calls the Lingxing network API. If network access fails because of sandbox restrictions, rerun the exact command with escalation approval.
- Do not edit hard-coded `startDate` or `endDate`; the script takes dates through `--start` and `--end`.
