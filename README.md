# Capstone Project Template
This is a Suitcase e-shop: Multi-page online store.

The website include key pages such as:
•	Homepage with featured products in a carousel and highlighted categories.
•	Catalog page with filtering, sorting, and pagination features.
•	Single Product Details page providing detailed information about a selected product.
•	About Us page containing details about the company and its team members
•	Contact Us page with a functional form.
•	Cart page where users can add, update, or remove products.


For set up project necessary:
• Start by creating a Git repository in `autocode.git.epam.com`. Click the "Start" button to fork a predefined template into project space.	
• Clone the repository locally: 'git clone <remote repository URL>'.
• Then run 'npm install' inside it to install dependencies from package.json.
•	Add SASS into your project: 'npm install sass --save-dev'.
• ADD a compile script to the package.json file to handle the compilation of all .scss files into .css files, placed in separate dist folder. 
•	Then run 'npm run dev' to compile and launch the project.

ESLint для JS:
npm install eslint --save-dev
npx eslint --init
Stylelint для SASS:
npm install stylelint stylelint-scss --save-dev
 "lint": "eslint src/js && stylelint src/scss/**/*.scss"
