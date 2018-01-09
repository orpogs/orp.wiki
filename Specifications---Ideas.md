**GOAL**
The goal is to find institutional documents through a web portal. Depending on the level of access and authorization, the user can choose to print a document. Automatically the document to be printed will be edited with the correct layout as well as the right quantity on a printer defined beforehand by the administrator and let us specify the profile of the user

**PORTAL**
- an open source OS like DEBIAN
- an open source web server like APACHE
- an open source DB like MariaDB
- etc...

**FONCTIONS**
- Access control
- Accept all printable Files like (pdf, docx, doc, etc...)
- Support a lot of Printer constructor like (HP, Lexmark, Ricoh, etc...)
- An all in one Package like ISO with all integrated
- An virtual server package compliant with major virtuals tools like ESX,...

**ACCESS**
4 levels access
   Level 1 = Guest
   The guest profile can view the public documents without authentication and print them on the default printer on their workstation or on one of the network printers they can access. It can not edit or modify the document options_

   Level 2 = Doc User
   The doc user profile is a profile with authentication that allows access to a larger database based on the level of authorization of its profile.
By default, it has preconfigured documents that can be printed on printers defined on the ORP server, often high-capacity printers dedicated to reprography.
The documents are already configured in terms of format, quantity, finish and editing destination

   Level 3 = Doc Manager
   The doc Manager profile can deposit reprographic documents, manage the access rights and set up parameters such as the format, the quantity, the destination printer. It can also delete documents. It has the ability to print impressions or manage the rights of DOC USER


   Level 4 = Administrator
  The Administrator doc profile can create, delete, and suspend user accounts. It can add network printers for reprographic flus. It can also manage the server

