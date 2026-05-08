# monthly_sales_report
Automatic generation of monthly sales settlement reports
## Monthly End Usage

Detailed instructions are documented in [`월말_실행_사용가이드.md`](./월말_실행_사용가이드.md).

### 1. Prepare Input Files

Place the monthly source Excel files in the project root.

Required input files:
- Business plan file containing `사업계획`
- `부품 대시보드.xlsx`
- `CS.xlsx`
- Subsidy/inventory file containing `보조금`, `재고`
- Contract list file containing `계약-기본`
- `부품매출.xlsx`
- Agency commission file containing `대리점`, `수수료`, `정산내역`

### 2. First-Time Setup

Run once on Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup_local_env.ps1
3. Main Monthly Report
Recommended monthly-end execution:

run_monthly_report.cmd
Main output:

monthly-sales-report.html
4. Additional Outputs
Monthly report only:

powershell -ExecutionPolicy Bypass -File .\run_reports.ps1 -Mode monthly
Dashboard/report bundle:

powershell -ExecutionPolicy Bypass -File .\run_reports.ps1 -Mode all
Additional outputs:

output/Monthly_Report.html
output/dashboard.html
5. Path Note
Examples in this project may use the original local path:

C:\dev\monthly_sales_report

If you cloned this repository elsewhere, replace that path with your own clone location, for example:

D:\workspace\monthly_sales_report
or
C:\Users\<your-name>\projects\monthly_sales_report

Use your cloned repository path consistently for input files, script execution, and output checks.
