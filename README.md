# CSSM CSI

A student web project built with PHP and CodeIgniter. It explores a document-sharing workflow with authentication, upload and file browsing.

## Project structure

| Component | Purpose |
| --- | --- |
| [Application](project/application/) | CodeIgniter application configuration and controllers |
| [User authentication](project/application/controllers/user_authentication.php) | Account and sign-in flow |
| [Uploads](project/application/controllers/upload.php) | File upload handling |
| [File display](project/application/controllers/file_display.php) | Browsing shared files |
| [Database schema](project.sql) | Original SQL input for the application |

The original project sits under `project/`. To inspect it locally, use an isolated PHP environment, configure a local database and review the SQL file before importing it. Use disposable sample data when testing upload or login behavior.
