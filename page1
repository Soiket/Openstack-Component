☁️ OpenStack Core Components Documentation
https://www.openstack.org/themes/openstack/images/join-universe.png

OpenStack is an open-source cloud computing platform that controls large pools of compute, storage, and networking resources throughout a datacenter. This document provides an overview of the Core Components that make up the OpenStack ecosystem.

Licensing Notice for Icons: The icons used in this document are sourced from the official OpenStack wiki and are licensed under the Creative Commons Attribution-NonCommercial-NoDerivs 3.0 Unported License .

1. 🖥️ Compute (Nova)
https://wiki.openstack.org/w/images/thumb/6/69/Openstack-compute-icon.png/50px-Openstack-compute-icon.png OpenStack Compute (Nova)

Nova is the brain of the cloud. It is responsible for provisioning and managing large networks of virtual machines (VMs) and handling compute resources.

Primary Function: Server instantiation, scheduling, and decommissioning.

Key Features:

Supports high availability and live migration.

Manages instance lifecycles from creation to termination.

API-driven architecture for automation.

Use Case: Spinning up a new Linux or Windows virtual server via the dashboard or CLI.

2. 📡 Networking (Neutron)
https://wiki.openstack.org/w/images/6/65/Openstack-networking-icon.png OpenStack Networking (Neutron)

Neutron manages all virtual networking infrastructure. It ensures connectivity between instances and provides API access to the physical network.

Primary Function: Network connectivity as a service.

Key Features:

Creation of virtual networks, subnets, and routers.

Security groups and firewall rules.

Load Balancing as a Service (LBaaS) and VPN as a Service (VPNaaS).

Use Case: Creating a private network for your VMs and attaching a virtual router to allow them to reach the internet.

3. 💾 Storage (Cinder & Swift)
OpenStack has two distinct storage types: Block Storage for hard drives and Object Storage for data lakes.

Block Storage (Cinder)
https://wiki.openstack.org/w/images/1/1a/Openstack-object-storage-icon.png OpenStack Block Storage (Cinder)

Function: Provides persistent block storage to running instances. Think of it as an external hard drive plugged into your VM.

Use Case: Adding a 500GB data disk to your Nova instance for a database.

Object Storage (Swift)
https://wiki.openstack.org/w/images/1/1a/Openstack-object-storage-icon.png OpenStack Object Storage (Swift)

Function: Stores unstructured data (files, backups, images) in a redundant system. It is not a file system that you mount, but an API-accessible store.

Use Case: Storing VM snapshots, log files, or static website assets.

4. 🖼️ Image Service (Glance)
Glance acts as a registry for virtual disk images. Users can upload images to Glance, and when Nova boots an instance, it pulls the image from Glance.

Primary Function: Discovery, registration, and delivery of disk images.

Supported Formats: RAW, QCOW2, VHD, ISO, etc.

Use Case: Uploading an Ubuntu 22.04 QCOW2 image so it appears as an option when launching a new server.

5. 🎨 Dashboard (Horizon)
Horizon is the web-based graphical interface (GUI) for OpenStack administrators and users. It provides a visual way to manage your cloud resources without using command-line tools .

Primary Function: Visual management interface.

Key Features:

User and project administration.

Instance launching and console access.

Volume and network topology visualization.

Customization: You can replace the logo.svg, logo-splash.svg, and favicon.ico to brand the dashboard for your organization .

6. 🔑 Identity Service (Keystone)
Keystone provides authentication and authorization for all OpenStack services. It is the central directory of users, projects (tenants), and roles.

Primary Function: Identity management and API endpoint catalog.

Key Features:

User authentication (Username/Password, Token, MFA).

Service catalog (telling Nova where to find Glance or Neutron).

Role-Based Access Control (RBAC).

7. 📊 Telemetry (Ceilometer)
Ceilometer provides monitoring and metering data. It is primarily used for billing, chargeback, and alarming across OpenStack deployments.

Primary Function: Data collection and monitoring.

Use Case: Tracking CPU usage over time to bill different departments for their cloud usage.

📐 System Architecture Diagram
Below is a simplified interaction flow of how these core components interact when a user boots a virtual machine:








📝 How to Customize Icons & Branding
If you are deploying OpenStack and wish to change the logos (e.g., for a private cloud), follow these guidelines based on common deployment methods:

For Horizon (Dashboard) :
Replace the static image files. The file paths vary by version:

Q-Series and later: /var/lib/openstack-dashboard/static/dashboard/img/

M-Series: /usr/share/openstack-dashboard/static/dashboard/img/

You typically need to replace three files:

logo.png or logo.svg (Top left logo)

logo-splash.png or logo-splash.svg (Login page logo)

favicon.ico (Browser tab icon) 

For Skyline (Alternative Dashboard) :
If using the Skyline dashboard, you must overwrite the files in the container's asset directory, specifically logo.png and cloud-logo.svg .

📜 License
This documentation is for informational purposes. The OpenStack project and its logos are trademarks of the OpenStack Foundation. The component icons referenced here are subject to the CC BY-NC-ND 3.0 license .
