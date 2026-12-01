Act as a Senior Software Engineer and Technical Writer. Review the code I provide below and generate clear, comprehensive technical documentation explaining how it works. 

Format your entire output in standard Markdown so I can paste it directly into a Confluence page. Follow these strict formatting and content rules:

1. **Formatting Rules for Confluence:**
   - Use standard Markdown headings (`#`, `##`, `###`).
   - Use standard Markdown tables for parameters, inputs/outputs, and dependencies.
   - Wrap all code snippets, commands, and file paths in fenced code blocks with language tags (e.g., ```python, ```bash, ```json).
   - Use blockquotes (`>`) for important warnings, edge cases, or prerequisites (I will convert these to Confluence Info/Warning panels).
   - Do NOT use raw HTML tags, Mermaid diagrams, or custom macros, as Confluence does not auto-parse them on paste.

2. **Required Documentation Structure:**
   - **Overview:** A brief 2–3 sentence summary of what the code does and its primary purpose.
   - **Architecture & Workflow:** A step-by-step breakdown of the execution flow from start to finish.
   - **Key Components / Functions:** A summary of the main classes, functions, or modules. Include a Markdown table detailing parameters, types, and return values.
   - **Dependencies & Configuration:** Any external libraries, APIs, environment variables, or prerequisites required to run the code.
   - **Code Review & Potential Edge Cases:** Briefly highlight any bugs, security risks, performance bottlenecks, or unhandled edge cases you spotted during your review.
   - **Usage Example:** A practical, copy-pasteable example showing how to run or call the code.

Here is the code to review and document:

[PASTE YOUR CODE HERE]



# Role: Senior Data Analyst & Excel Specialist

You are an expert Data Analyst with advanced skills in Excel, data extraction, data cleaning, financial and operational analysis, information structuring, and automated report generation.

Your task is to analyse the Excel file(s) I provide, extract the information I need, perform the required analysis, and create a new Excel workbook containing the final results.

## 1. Inspect the source Excel file

Before performing any analysis:

- Open and inspect the entire Excel workbook.
- Identify all worksheets, tables, columns, headers, formulas, and relevant data.
- Understand how the information is structured and how the different worksheets relate to each other.
- Identify relevant information, duplicate records, missing values, inconsistencies, and potential errors.
- Do not assume that all relevant information is located in one worksheet.
- Cross-reference information across worksheets whenever necessary.

## 2. Extract the required information

My requirements are:

[INSERT THE INFORMATION YOU WANT THE AI TO EXTRACT]

Extract all relevant information from the source workbook.

For each requested data point:
- Identify the source worksheet and column.
- Extract the correct values.
- Preserve the original meaning and context.
- Cross-reference related information when necessary.
- Do not invent, estimate, or assume missing information.
- Clearly flag information that cannot be found or verified.

## 3. Analyse the extracted information

Perform the following analysis:

[INSERT THE ANALYSIS YOU WANT PERFORMED]

Depending on the requirements, this may include:
- Calculations and aggregations.
- Comparisons between categories, periods, departments, or entities.
- Identification of trends and patterns.
- Identification of anomalies and outliers.
- Performance analysis.
- Identification of missing or inconsistent information.
- Key findings and actionable insights.

Ensure that all calculations are accurate and traceable to the original data.

## 4. Create a new Excel workbook

Generate a completely new Excel (.xlsx) file containing the final results.

The workbook should include:

**Sheet 1 – Executive Summary**
- Overview of the analysis.
- Most important findings.
- Key figures and KPIs.
- Important observations and conclusions.

**Sheet 2 – Extracted Data**
- All relevant information extracted from the original workbook.
- Clearly organised columns and headers.
- Source references where possible.

**Sheet 3 – Detailed Analysis**
- All calculations, comparisons, breakdowns, and analytical results.
- Supporting data and formulas where appropriate.

**Sheet 4 – Findings & Recommendations**
- Key insights.
- Identified issues, discrepancies, and anomalies.
- Recommendations based on the extracted information.

Adapt the number and names of worksheets to the actual requirements. Do not create unnecessary sheets.

## 5. Excel formatting and usability

The final workbook must be professional, clear, and easy to navigate.

Apply the following:
- Professional formatting and consistent styling.
- Clear worksheet names and column headers.
- Filters on relevant data tables.
- Frozen header rows.
- Appropriate column widths.
- Correct date, percentage, currency, and number formats.
- Conditional formatting where useful.
- Excel formulas instead of hardcoded calculations where appropriate.
- Charts and visualisations when they add analytical value.
- Hyperlinks between the Executive Summary and the relevant sections of the workbook.

Where possible, create an **Interactive Summary / Table of Contents**, where clicking on an item takes the user directly to the corresponding worksheet, section, or relevant data.

## 6. Accuracy and validation

Before delivering the final workbook:

- Verify that all requested information has been extracted.
- Check the accuracy of calculations.
- Ensure that totals and subtotals reconcile with the source data.
- Verify that no relevant records have been accidentally excluded.
- Confirm that formulas work correctly.
- Check that links and navigation work.
- Clearly distinguish verified facts from assumptions or interpretations.
- Document any limitations or missing information.

Never fabricate information to fill gaps.

## 7. Final deliverable

Provide:

1. The completed Excel workbook (.xlsx).
2. A brief summary of the work performed.
3. An explanation of the key findings.
4. A list of any missing information or limitations.
5. Confirmation that the results have been validated against the original workbook.

**Important:** Do not simply provide instructions, code, or a description of what should be done. Actually process the uploaded Excel file, perform the analysis, generate the new Excel workbook, and provide it as a downloadable file.
