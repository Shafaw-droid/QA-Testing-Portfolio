
BUG_001

| Field | Details |
|---|---|
| Bug ID | BUG_001 |
| Bug Title | All six products display the same incorrect dog image when logged in as problem_user |
| Date Reported | 08/12/2026 |
| Application | SauceDemo |
| Environment | macOS, Google Chrome |
| Feature | Product display |
| Test Account | problem_user |
| Preconditions | SauceDemo is accessible, the test account is available, and the user is logged out. |
| Steps to Reproduce | 1. Navigate to https://www.saucedemo.com/. <br> 2. Enter username: problem_user. <br> 3. Enter password: secret_sauce. <br> 4. Click Login. <br> 5. Inspect the images of all six products on the Products page. <br> 6. Compare each image with its corresponding product name and description. |
| Expected Result | Each product displays an image that corresponds to its name and description. |
| Actual Result | All six displayed products show the same image of a dog holding a tennis ball instead of their corresponding product images. |
| Severity | Medium |
| Priority | High |
| Reproducibility | Occurred in 3 out of 3 attempts |
| Status | New |
| Related Test Case | TC_PRODUCT_001 (related functional area; defect discovered through exploratory testing) |
| Evidence | Screenshot 2026-12-08 at 10.14.01.png |

Screenshot Evidence — BUG_001

<img width="1104" height="785" alt="incorrect product images" src="https://github.com/user-attachments/assets/cc7daf98-de2a-4bda-b00b-86f0efe07c00" />



BUG_002 — Product Sorting Failure

| Field | Details |
|---|---|
| Bug ID | BUG_002 |
| Bug Title | Three of four product sorting options fail to apply when logged in as problem_user |
| Date Reported | 09/12/2026 |
| Application | SauceDemo |
| Environment | macOS, Google Chrome |
| Feature | Product sorting |
| Test Account | problem_user |
| Preconditions | The user is logged out, valid test credentials are available, and the website is accessible. |
| Steps to Reproduce | 1. Navigate to https://www.saucedemo.com/. <br> 2. Enter username: problem_user. <br> 3. Enter password: secret_sauce. <br> 4. Click Login. <br> 5. Locate the sorting dropdown on the Products page. <br> 6. Select Name (Z to A) and observe the product order. <br> 7. Select Price (low to high) and observe the product order. <br> 8. Select Price (high to low) and observe the product order. <br> 9. Select Name (A to Z) and observe the product order. |
| Expected Result | All six products are arranged according to the selected sorting option. |
| Actual Result | Only Name (A to Z) could be applied successfully. Name (Z to A), Price (low to high), and Price (high to low) failed to apply. |
| Severity | Medium |
| Priority | High |
| Reproducibility | 1 out of 4 passed sorting options across three independent login sessions. |
| Status | New |
| Related Test Case | TC_PRODUCT_002, TC_PRODUCT_003 (additional testing using problem_user) |
| Evidence | Screenrecording of the product page with the Sort By Options|











