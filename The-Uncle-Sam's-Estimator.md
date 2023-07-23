# The Uncle Sam's Estimator
## Summary
The Uncle Sam’s Estimator is used for estimating the taxes owed to Uncle Sam (Federal and State) based on the stocks/investments/awards you are planning to sell. This estimator tool will help you identify the most appropriate investments that you could sell to pay minimum taxes. It is also useful to avoid penalties by knowing the estimated tax beforehand based on your investments.

## Implementation
### Components
- Personal non-identifiable information
  - Status (married/single)
  - Student/Employee/Senior Citizen
  - State
  - Company
- Annual Income
  - Salary
  - ESPP contribution
  - RSU awards
  - Misc. income (interest, dividends, etc.)
- Pre-tax contributions
  - 401(k)
  - Individual Retirement Account contributions
  - Health Savings Account contributions
  - Student loan interest
- Standard deduction
  - Single
  - Married and filing jointly
  - Married and filing separately
  - Head of household
- Itemized deduction
- Taxes
  - Federal
  - State
  - FICA
    - Social security
    - Medicare tax
    - Medicare surtax

### Flow
- Verify Personal Non-identifiable Information of the user to accurately estimate the taxes.
- Verify that the annual income is added by the user. This income will be used as the base income to calculate the Annual Gross Income (AGI) and taxable income in the steps below.
- Verify that the pre-tax contributions are added based on the IRS limits
- Calculate AGI using the base annual income and pre-tax contributions
- Calculate taxable income based on the standard deduction obtained using the filing status of the user
- Calculate estimated federal income tax
- Calculate estimated state income tax
- Calculate estimated FICA tax
- Calculate estimated total tax