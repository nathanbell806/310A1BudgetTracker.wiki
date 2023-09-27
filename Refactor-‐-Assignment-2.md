# Refactor Details

## Introduction
Refactoring the Budget Tracker application has been a pivotal and strategic work aimed at elevating product quality and enhancing the maintainability of the underlying code-base. This effort is closely aligned with the principles discussed in week 7's lecture on legacy code, emphasizing the significance of addressing technical debt and modernizing software systems.

The refactor was instrumental in tackling several critical aspects of the application, ultimately yielding a more user-friendly and efficient tool for personal finance management. In this report, we delve into the multifaceted improvements brought about by this endeavor, encompassing the complete overhaul of the user interface (UI) and user experience (UX), the rectification of screen compatibility issues, the introduction of new features, and crucially, how these enhancements have rendered the code-base more maintainable and sustainable for future development.

## Redesigned UI/UX

The most prominent and transformative change in these refactors centered around the comprehensive overhaul of the Budget Tracker application's User Interface (UI) and User Experience (UX). The previous UI was cluttered, and had unnecessary elements, severely hampering user navigation and comprehension. 

The previous design had started to hinder user engagement due to its dated appearance and cluttered layout. We found it increasingly challenging to navigate and comprehend the application effectively. The redesigned UI created a cleaner, more visually appealing appearance for the application. We eliminated Visual clutter and simplified the interface to create a more elegant user atmosphere. The design was modernized to attract and retain users, making the Budget Tracker a more compelling tool for managing personal finances.

In the refactor, we conscientiously embraced modern design principles, focusing on minimalism, consistency, and user-centered design. This approach fostered an environment where users could engage with the application effortlessly.

In addition to the visible UI/UX enhancements, it's noteworthy that the code-base for the new design has undergone substantial improvements. The new code for UI/UX is notably better, cleaner, and shorter than its predecessor.

We took several measures to ensure this. We refactored the code to follow a modular and reusable structure, reducing redundancy and making it easier to maintain. Complex logic and convoluted code paths were simplified, reducing code complexity. We reduced the number of unnecessary JavaFX elements that restricted future scalability. The revised version now contains more appropriate JavaFX elements that are easier for future developers to work with and promotes scalability.

By improving the UI/UX of the application, we have created a visually appealing and user-friendly interface and ensured that the application's underlying architecture is robust, maintainable, and scalable, setting a solid foundation for future development and enhancements.

## Corrected Aspect Ratio for Screen Compatibility

Previously, the application had the screen size locked to be 1920 x 1080 which was too large to fit on most device screens, which resulted in display issues on various screen sizes. In the refactor, we have ensured that the application now fits most screen sizes without sacrificing usability or visual quality. This improvement provides a consistent and visually pleasing user experience across different devices and resolutions.

## New Feature: Export to CSV File

One of the significant enhancements introduced during the refactoring is adding the "Export to CSV" feature. This feature allows users to export their financial data to a CSV file, making it easier to analyze their spending patterns, create custom reports, or integrate their data with other financial tools. This feature empowers users with more control and flexibility over their financial data.

## New Feature: Forecasting

Another important addition is the forecasting feature. This feature leverages historical financial data to give users insights into future economic trends and potential financial outcomes. Users can now make more informed decisions and plan for their financial goals more effectively. This addition aligns with the core purpose of the Budget Tracker application, which is to help users achieve financial stability and work towards financial freedom.

## Fix: Build Configurations for Sonar

During the Budget Tracker application refactor, we addressed critical Sonar build configuration issues that previously hindered our development workflow. The previous Sonar build configuration would not work with the workflow we had to follow on GitHub. This brought challenges, including inconsistent code analysis, integration delays, and limited quality control. To resolve these issues, we refined and customized the Sonar configurations to align with our workflow, seamlessly integrated Sonar into our CI pipeline, and automated code quality assessments. Consequently, this effort significantly enhanced code quality streamlined our development process, and ensured adherence to best practices, reinforcing our commitment to long-term maintainability in line with the principles discussed in week 7's lecture on legacy code.

## Fix: Project Structure

During the Budget Tracker application refactor, we identified and resolved inconsistencies in the project structure, particularly the misplacement of controller classes within incorrect packages (BudgetCategoriesController and CategoryItemController). This structural realignment was essential to enhance code organization and maintainability. We identified the issues and reorganized and relocated the affected classes to appropriate packages, aligning with the rest of the code-base. This restructuring improved code maintainability by enhancing discoverability and facilitating efficient development and troubleshooting.
