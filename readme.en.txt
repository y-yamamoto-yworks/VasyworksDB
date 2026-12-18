**1. About Vasyworks**

Vasyworks is the collective name for a suite of systems designed to register and publish vacancy information in the rental property management industry. It is primarily intended for use by rental property management businesses (both corporate and individual) to share vacancy information for their managed properties with rental brokerage agencies.

Vasyworks consists of multiple projects, including VasyworksDB (database construction project), VasyworksMGR (vacancy information data management project), VasyworksLIST (vacancy information listing project), VasyworksAPI (vacancy information API project), and VasyworksSEARCH (vacancy information search project).

For a general overview of Vasyworks, please refer to the website at the URL below:

## --

Vasyworks: Free Open-Source Rental Vacancy Information System [For Rental Property Management Businesses]

[https://vasyworks.yworks.net](https://vasyworks.yworks.net)

A Docker test environment is also available so you can verify how it works:

[https://github.com/y-yamamoto-yworks/Vasyworks-Docker](https://github.com/y-yamamoto-yworks/Vasyworks-Docker)

**2. About VasyworksDB (Database Construction Project)**

VasyworksDB is a project for building and managing the Vasyworks database. It uses PostgreSQL as its DBMS. Changes to the Vasyworks database, such as adding new fields, are also performed using VasyworksDB.

**3. About the VasyworksDB License**

The source code and table designs of this software are copyrighted works of Yasuhiro Yamamoto and may be used under the terms of the AGPLv3 (with an additional exception clause).

* **Direct operation and modification by end users (no disclosure obligation):**
If an end user—such as a property management company or a self-managing property owner (whether an individual, corporation, or organization)—directly operates or modifies this program themselves without outsourcing to an external party, for the purpose of their own business or activities, operating their own website, or providing information or services to their own customers or users, they are exempt from the source code disclosure obligation under Section 13 of the AGPLv3. You may use it with confidence.
* **Contracted modification and operation by third-party vendors, systems integrators, etc. (disclosure obligation applies):**
If a third party—such as a software development company, contractor, systems integrator, or freelancer—modifies, builds, or operates this program on behalf of an end user under commission (including contract work, outsourcing, setup/deployment services, feature additions, maintenance, etc.), the exception clause does not apply, and the source code disclosure obligation applies in accordance with the AGPLv3.
* **Providing this program as a managed service / SaaS (disclosure obligation applies):**
If this program itself (or substantially equivalent hosting, SaaS, PaaS, or managed services) is provided or resold as a service to third parties, the exception clause does not apply, and the source code disclosure obligation applies in accordance with the AGPLv3.

*Note: In the cases above where disclosure obligations apply, you must obtain a separate commercial license from the copyright holder to be exempt from the source code disclosure obligation.*

Please refer to the `LICENSE` file for full details and the official terms.

**4. Operating Environment**

The development environment is as follows:

* OS: Ubuntu 24.04
* Nginx 1.24.0
* PostgreSQL 16
* Python 3.12
* Django 5.2

**5. Installation**

Please refer to the following URL:

[https://vasyworks.yworks.net/index.php/install/](https://vasyworks.yworks.net/index.php/install/)
