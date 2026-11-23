![A logo with a globe and a keyhole

Description automatically generated](images/image1.png)f

| Concerto GUI User Guide |            |
| ----------------------- | ---------- |
| Beneficary              | IMT        |
| Dissemination Level:    | PUBLIC     |
| Date:                   | 15/08/2026 |
|                         |            |
|                         |            |
|                         |            |
|                         |            |

Table of Contents

[1 Introduction 5](#1-introduction)

[1.1 Overview 5](#11-overview)

[1.2 History 5](#12-history)

[1.3 Source code 5](#15-source-code)

[1.4 Installation 5](#16-installation)

[2 Concerto GUI 6](#2-concerto-siem-gui)

[2.1 Introduction 6](#21-introduction)

[2.2 Important notice 6](#22-important-notice)

[2.3 Authentication 6](#23-authentication)

[2.4 Overview 7](#24-overview-alerts-and-log-dashboards)

[2.4.1 Navigation menus 8](#241-navigation-menus)

[2.4.2 Risk overview 9](#242-risk-overview)

[2.4.3 Tabs 9](#243-tabs)

[2.4.4 Control menu 9](#244-control-menu)

[2.4.5 Search bar 10](#245-search-bar)

[2.4.6 OneClick Menu 11](#246-oneclick-menu)

[2.4.7 Timeline 11](#247-timeline)

[2.4.8 Data dashboard 12](#248-data-dashboard)

[2.4.9 Table configuration menu 13](#249-table-configuration-menu)

[2.4.10 Action menu 14](#2410-action-menu)

[2.5 Alert 14](#25-agregated-alerts-and-logs-)

[2.5.1 Alerts 14](#_Toc238146754)

[2.6 Analyse 15](#26-analyse)

[2.7 Archive 15](#27-archive)

[2.8 Admin 15](#28-admin)

[2.8.1 Access control 15](#281-access-control)

[2.8.2 Configuration 19](#282-configuration)

[2.8.3 Preferences 19](#283-preferences)

[3 Configuration files 20](#3-configuration-files)

[3.1 Auth.conf 20](#31-authconf)

[3.2 prewikka.conf 21](#32-prewikkaconf)

[3.3 menu.yml 25](#33-menuyml)

[3.4 idmefv2.conf 26](#34-idmefv2conf)

[3.5 logs.conf 28](#35-logsconf)

List of Figures

Figure 1 : Authentication screen 6

Figure 2 : Alert Dashboard 7

Figure 3 : Alert Dashboard Annoted 8

Figure 4 : Risk Overview 9

Figure 5 : Search bar 10

Figure 6 : OneClick Menu 11

Figure 7 : Timeline 11

Figure 8 : Alert details 12

Figure 9 : IDMEFv2 details 12

Figure 10 : Columns sorting 13

Figure 11 : Columns configuration 13

Figure 12 : Action menu 14

Figure 13 : Users tab 15

Figure 14 : Account information 16

Figure 15 : Groups tab 17

Figure 16 : Group information 17

Figure 17 : Filters tab 18

Figure 18 : New filter 19

Figure 19 : My account preferences 20

List of Tables

Table 1: Navigation menu 8

Table 2: Control menu 9

Table 3: Account information 16

# 1 Introduction

## 1.1 Overview

Concerto SIEM is an open-source security monitoring solution. Its objective is to centralize all kind of security events may they be cyber, physical or due to natural and human hazards. Concerto SIEM can be considered as the first SIEM monitoring all securities of an organization as it isn't limited to cybersecurity.

## 1.2 History

Concerto SIEM is the official fork of former Prelude SIEM project (<https://github.com/Prelude-SIEM/>)

Prelude SIEM project started in 1998 as Prelude IDS a simple IDS probes. In 2002, Prelude merges with the Trithème project and becomes an "hybrid" IDS implementing IDMEFv1 (RFC 4765). Prelude IDS was a SIEM before the name was coined by Gartner in 2005. Later on a commercial Prelude SIEM was developed in parallel of the Prelude OSS project. Prelude SIEM was using natively the IDMEFv1 format (RFC 4765)

Prelude SIEM development and commercialisation has been stopped in 2020 and part of the former development team forked the project in Concerto SIEM. Concerto SIEM is the first SIEM implementing the IDMEFv2 format thus offering the possibility to manage all type of incident in the same awareness platform (Cyber, Physical and NatHaz events).

Concerto SIEM collects, normalizes, sorts, aggregates, correlates and reports all security-related events independently of the product brand or license giving rise to such events.

## 1.3 IDMEF: Incident detection message exchange format

Concerto SIEM uses internally the IDMEFv2 format based on the ongoing IETF Drafts:

- [draft-lehmann-idmefv2 - The Incident Detection Message Exchange Format version 2 (IDMEFv2)](https://datatracker.ietf.org/doc/draft-lehmann-idmefv2/)
- [draft-lehmann-idmefv2-https-transport - Transport of Incident Detection Message Exchange Format version 2 (IDMEFv2) Messages over HTTPS](https://datatracker.ietf.org/doc/draft-lehmann-idmefv2-https-transport/)

IDMEFv2 is a JSON format describing incidents. IDMEFv2 is using few operational classes: Alert, Analyzer, Sensor, Source and Target and an Attachement Class for "additional data". The format is simple, high level (to be able to deal with all kinds of incidents) and universal. The transport choice is HTTPs for the same reason as JSON: simplicity and popularity.

## 1.4 Architecture

Concerto SIEM is using popular backend components:

| **Component**                 | **Main Feature(s)**                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Kafka**                     | Acts as the central message bus. All data, from raw logs to processed alerts, moves through Kafka topics (e.g., my_collected, my_proccessed) between different processing stages.                                                                                                                                                                                                                                  |
| **Zookeeper**                 | Provides centralized service for maintaining configuration and coordination of the Kafka brokers.                                                                                                                                                                                                                                                                                                                  |
| **Kafdrop**                   | A web user interface for monitoring and managing the Kafka cluster, allowing you to see message flow across topics for debugging.                                                                                                                                                                                                                                                                                  |
| **Elasticsearch**             | Serves as the primary datastore, storing both **IDMEFv2 alerts** and raw **logs** in separate indexes. Note that alerts and raw logs indexes are created when first data is pushed to Concerto.                                                                                                                                                                                                                    |
| **Logstash**                  | The workhorse for **data manipulation, detection, and correlation**. Its tasks include:<br>• Receiving logs via Syslog (TCP/UDP on port 6514) and IDMEFv2 alerts (HTTP on port 4690).<br>• Parsing logs using **Grok patterns** and rules to detect incidents.<br>• Enriching and translating parsed data into the **IDMEFv2 format**.<br>• Sending processed data to Kafka and then to Elasticsearch for storage. |
| **GUI<br>(Web Interface)**    | The main user interface for the SIEM, based on the open-source Prelude-SIEM GUI (Aka Prewikka). This is where operators view alerts and logs.                                                                                                                                                                                                                                                                      |
| **Correlator**                | A dedicated engine that uses YARA-like rules to perform correlation across alerts and events, identifying more complex patterns and incidents                                                                                                                                                                                                                                                                      |
| **PostgreSQL**                | The database used by the web interface to store user customizations, views, and configurations.                                                                                                                                                                                                                                                                                                                    |
| **NGINX<br>(Test Webserver)** | Optional: An included test webserver that generates access logs (including 403, 404, 500 errors) to help test the SIEM's log collection and analysis pipeline.                                                                                                                                                                                                                                                     |

Figure 1: Concerto SIEM components

![](images/image2.png)

Figure 2 : Concerto SIEM macro architecture

## 1.5 Source code

Concerto SIEM is composed of two main projects hosted on GitHub:

- Concerto SIEM backend: <https://github.com/IDMEFv2/Concerto-SIEM>
- Concerto SIEM GUI: <https://github.com/IDMEFv2/Concerto-SIEM-GUI>

## 1.6 Installation

Installation guide is available at:

- <https://github.com/IDMEFv2/Concerto-SIEM/blob/main/README.md>

# 2 Concerto SIEM GUI

## 2.1 Introduction

Concerto-SIEM GUI is highly configurable. The exact content of the GUI will depend on several criteria: actual plugins activated, GUI configuration, your user rights, etc.

This document describes all the Concerto GUI concepts and will need to be adapted to your local configuration.

## 2.2 Important notice

This document assumes that you have installed Concerto SIEM following the "default" installation with podman (see [Concerto SIEM Installation guide](https://github.com/IDMEFv2/Concerto-SIEM/blob/main/README.md))

Concerto SIEM is a fork of Prelude OSS. In Prelude the GUI was called "Prewikka" so you will find some places where this name is still used to describe Concerto-SIEM GUI.

Following the "Podman" installation the different configuration files are in Concerto-SIEM/gui/config:

- auth.conf
- idmefv2.conf
- logs.conf
- menu.yml
- prewikka.conf

See Configuration chapter for more details on those files.

## 2.3 Authentication

Concerto SIEM GUI is a lightweight application accessible through a Web browser.

The first step to access the GUI is authenticating to [https://_IP-of-your-Concerto-SIEM_:8000/](https://IP-of-your-Concerto-SIEM:8000/).

![](images/image3.png)

Figure 3 : Authentication screen

You must enter the login and password depending on options specified in the Prelude GUI configuration file (auth.conf).

By default, the local authentication mode is selected.

Note: Default administrator login and password are specified using the initial_admin_user and initial_admin_pass options. These options can be changed in the \[auth\] section of the auth.conf configuration file

The default administrator credentials are the following:

- Login: admin;
- Password: admin.

This password should be changed quickly if you are in production (See ADMIN menu)

## 2.4 Overview: alerts and log dashboards

Once authenticated, the dashboard main page appears:

![](images/image4.png)

Figure 4 : Alert Dashboard

The GUI is composed of several areas:

- Navigation menus
- Risk overview
- Tabs
- Control menu
- Search area
- Timeline
- Data dashboard
- Table configuration menu
- Action menu

![](images/image5.png)

Figure 5 : Alert Dashboard Annoted

### 2.4.1 Navigation menus

The navigation menu is displayed on the upper left part of the GUI. The order in which sections are displayed can be specified in the menu configuration file: menu.yml

Navigation menu sections are grouped in four entries by default (ALERT, ANALYSE, ARCHIVE, ADMIN and ?). Clicking on one of these menus shows the associated sections

Table 1: Navigation menu

| ALERT   |                |                   |                                     |
| ------- | -------------- | ----------------- | ----------------------------------- |
|         | Alerts         |                   |                                     |
|         |                | Alerts            | Alerts dashboard                    |
|         |                | Aggregated alerts | Aggerated alerts graph              |
| ANALYSE |                |                   |                                     |
|         | Statistics     |                   |                                     |
|         |                | Alerts            | Alerts statistics graphs            |
| ARCHIVE |                |                   |                                     |
|         | Events         |                   |                                     |
|         |                | Logs              | Log dashboard                       |
| ADMIN   |                |                   |                                     |
|         | Access Control |                   |                                     |
|         |                | Users             | User management                     |
|         |                | Groups            | Group management                    |
|         | Configuration  |                   |                                     |
|         |                | Scheduling        | Scheduled job management            |
|         | Preferences    |                   |                                     |
|         |                | My account        | Account preferences                 |
|         |                | Filters           | Filters management                  |
| ?       |                |                   |                                     |
|         | Apps           |                   | Apps/Plugins version and activation |
|         | Help           |                   | User guide                          |
|         | About          |                   | Concerto Version                    |
|         | Logout         |                   | Login out                           |

### 2.4.2 Risk overview

![](images/image6.png)

Figure 6 : Risk Overview

The risk overview presents indicators allowing operators to have a first idea of their information system security state. Those indicators are refreshed every 30 seconds. The values ​​are displayed based on the control menu settings.

The following indicators are available:

- Archive: Numbers of raw logs stored
- Alerts: Number of alerts for each security priority

The displaying of indicators depends on active Apps. For instance, log indicators can't be shown if the Logs app is not installed or up-to-date.

### 2.4.3 Tabs

### 2.4.4 Control menu

![](images/image7.png)

Control menu defines what information is displayed in the data dashboard.

Table 2: Control menu

| **Action**                              | **Features**                                                                                                                                                                                                                                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Filter                                  | Allows you to select an IDMEF filter that was previously defined, or to create a new filter.<br><br>The selected filter can be applied to data present in the current view by clicking on the Apply button (magnifying glass). Filter creation is described in Filters tab section.                         |
| Entity                                  | Allows you to select an entity if you have one or more entity for your user. This menu is<br><br>also available if you have the TENANT MANAGEMENT permission.                                                                                                                                               |
| Refresh                                 | Allows you to configure the refresh interval for every page where this menu is visible: select<br><br>the interval, then click on the Apply button (magnifying glass).                                                                                                                                      |
| Period                                  | Allows you to select a period to show only information on data that were collected or gen-<br><br>erated during the corresponding time interval. The time interval can be defined by minutes, hours, days, months or years. Example: if you select "1" month, data from the last 30 days will be displayed. |
| Time information<br><br>(start and end) | Allows you to visualize the temporal representation of the period. It can also be used to<br><br>force a particular time period if you choose "Custom" period.                                                                                                                                              |
| Apply (magnifying<br><br>glass button)  | Allows you to apply your configuration.                                                                                                                                                                                                                                                                     |
| Configure (cog<br><br>button)           | Allows you to access the configuration parameters of the current page. This button is not<br><br>clickable when the page has no specific options.                                                                                                                                                           |
| Help (? button)                         | Allows you to access the online help, directly on the chapter associated with the current<br><br>page. (Not implemented yet)                                                                                                                                                                                |

By clicking on the Apply button, the new parameters are automatically saved for the current user, so that they can be retrieved when accessing the same page later.

Note: The time parameters are saved globally, allowing to browse between pages while keeping the same time period.

Note: The online help is also available in the menu ? → Help

### 2.4.5 Search bar

The search bar can operate according to two syntaxes:

- Lucene search: key:value based syntax used by most search engines.
- Criterion search: Prelude SIEM specific and boolean-oriented syntax.

Note: The control menu is considered when searching.

Typing in the search bar will open a completion menu. It displays the searchable fields as well as the user's search history.

![](images/image8.png)

Figure 7 : Search bar

Search examples in Lucene mode:

- "login" searches data containing the "login" keyword;
- "login failed" searches data containing the "login" keyword and the "failed" keyword;
- "login OR failed" searches data containing the "login" keyword or the "failed" keyword;
- "entityname:acme" searches data whose entityname attribute is "acme";
- "-priority:low" searches data whose priority attribute is not "low".

Search results

The search results are represented as a chart followed by a table. These elements contain all data matching the query typed in the search bar. The chart is configurable in the view parameters.

Note: On the page dedicated to logs, and when the Lucene mode is selected, the elements searched by the user and found in the data are highlighted in the table.

### 2.4.6 OneClick Menu

![](images/image9.png)

Figure 8 : OneClick Menu

Actions can be performed from the table. By clicking left on data in the different columns, a contextual "OneClick" menu appears with the following sections:

- Search: allows simple manipulations on the search bar with the following possibilities:
- Add to search: add the selected value in the search bar and perform the query automatically. The current page is updated with the new results;
- Exclude from search: add the selected value in the search bar and force the absence of the value in the results;
- New search: create a new query with only the selected value as filter;
- Group by . . . : allows grouping data automatically by the selected field and displays the data repartition as a chart;
- Actions: allows to execute actions from the selected data. For instance the execution of a system command with an IP address as argument. The available actions are specific to each data type.
- Informations: allows to get more detailed information about the selected column without the need to access the full data.

### 2.4.7 Timeline

![](images/image10.png)

Figure 9 : Timeline

Timeline shows numbers of data spread over the time period set in the control menu.

Two graphs are available through the clog button of the control menu: Timebar or Timeline

You can "drill down" the timeline by clicking on a bar. Control menu period and data table will be set accordingly.

Timeline can he hidden by clicking on its label.

### 2.4.8 Data dashboard

#### 2.4.8.1 Data details

Data (events and logs) are represented in columns. The collums and their order can be configured by clicking on the cog button bellow the table in the configuration menu

![](images/image11.png)

Figure 10 : Alert details

By clicking on the + symbol at the left of each table row, the whole metadata of the row appear. Buttons give a quick access to the following actions:

• Click on the metadata name: triggers the grouping by this field;

• Click on the magnifying glass with "+": triggers the addition of the data to the search;

• Click on the magnifying glass with "-": triggers the exclusion of the data in the search;

#### 2.4.8.2 IDMEFv2 details

You can access IDMEFv2 details by clicking on "CreateTime" field

![](images/image12.png)

Figure 11 : IDMEFv2 details

### 2.4.9 Table configuration menu

#### 2.4.9.1 Columns sorting

The columns can be sorted, by clicking on the column header. After a first click, data are sorted by ascending order.

![](images/image13.png)

Figure 12 : Columns sorting

Successive clicks are used to alternate between the following states:

• Sort by ascending order;

• Sort by descending order;

• No sort

#### 2.4.9.2 Columns configuration

The columns of the table can be removed/added/ordered by clicking on the cog button in the bottom left corner of the table.

![](images/image14.png)

Figure 13 : Columns configuration

#### 2.4.9.3 Pagination

![](images/image15.png)

A pagination mechanism is available at the bottom of the table. It allows users to navigate through the different pages:

- <<: Access to the first page;
- <: Access to the previous page;
- Page x of y : Direct access to the given page;
- \>: Access to the next page;
- \>>: Access to the last page;
- dropdown list: Choose the number of entries displayed per page. (10, 20, 30 , 50, 100)

The number of results and the position of the displayed entries among these results are displayed at the bottom right of the table.

### 2.4.10 Action menu

![](images/image16.png)

Figure 14 : Action menu

The action menu can be activated from the cog button in the control menu.

A column of checkboxes will appear on the left of all datas.

Action available are:

- Delete: Datas selected will be deleted
- CSV export: Datas selected will be exported in CSV format
- JSON export: Datas selected will be exported in JSON format

## 2.5 Agregated Alerts and logs

![](images/image17.png)

Figure 15: Agregated alerts

Agregated Alerts

The aggregation tab allows operators to regroup data according to certain metadata determined by the user.

The page contains:

- A search bar to apply filters on displayed data.
- An aggregation bar to group by the wished metadata. It is possible to aggregate by several metadata:
- A time unit: minute, hour, day, month or year;
- Every field associated to the data type.
- A table presenting the results of the aggregation with as many columns as grouping fields, as well as a column indicating the number of corresponding data.

• A chart representing the same results as the table.

It is possible to click on a table value or a chart entry to visualize the corresponding data unitarily.

It is possible to change the chart type and the maximal number of hosts to display by using the view parameters (clog button):

• Chart type: The type of representation to use (line, bar, radar, pie, . . . )

• Limit: Number of hosts to display

![](images/image18.png)

Figure 16: Aggregated PIE

## 2.6 Analyse

![](images/image19.png)

Figure 17: Analyse tab

The analyse page displays statistics on stored alerts:

| **Graph**                              | **Description**                                                      |
| -------------------------------------- | -------------------------------------------------------------------- |
| Categorization                         |                                                                      |
| Top 5 Alert categories trends          | Timeline displaying the distribution of alerts by severity.          |
| Top 5 Alert Categories                 | Pie chart displaying the distribution of alerts by severity.         |
| Top 5 Alert Priorities                 | Pie chart displaying the distribution of alerts by severity.         |
| Top 5 Alert Status                     | Pie chart displaying the distribution of alerts by severity.         |
| Top 5 Alert Types                      | Pie chart displaying the distribution of alerts by type.             |
| Sources                                |                                                                      |
| Top 5 sources addresses                | Pie chart displaying the distribution of sources by ip addresses.    |
| Top 5 sources users                    | Pie chart displaying the distribution of sources by users.           |
| Targets                                |                                                                      |
| Top 5 targeted addresses               | Pie chart displaying the distribution of sources by ip addresses.    |
| Top 5 targeted ports                   | Pie chart displaying the distribution of sources by ports.           |
| Top 5 targeted users                   | Pie chart displaying the distribution of sources by users.           |
| Top 5 targeted Services                | Pie chart displaying the distribution of sources by services.        |
| Top 5 targeted Locations               | Pie chart displaying the distribution of sources by location.        |
| Top 5 targeted categories              | Pie chart displaying the distribution of sources by categories.      |
| Analyzers                              |                                                                      |
| Top 5 analyzers class trends           | Timeline displaying analyzers class trends..                         |
| Top 5 analyzers categories             | Pie chart displaying the distribution of analyzers by \[Host\]Names. |
| Top 5 analyzers Models                 | Pie chart displaying the distribution of analyzers by models.        |
| Top 5 analyzers Categories             | Pie chart displaying the distribution of analyzers by categories.    |
| Top 5 analyzers Addresses              | Pie chart displaying the distribution of analyzers by ip addresses.  |
| Top 5 analyzers Locations              | Pie chart displaying the distribution of analyzers by locations.     |
| Metrology                              |                                                                      |
| Number or sources addresses            |                                                                      |
| Number or targeted addresses           |                                                                      |
| Number of alerts                       |                                                                      |
| Number of alerts per analyzer category |                                                                      |

## 2.7 Archive

## 2.8 Admin

### 2.8.1 Access control

It is possible to define very precisely which information the operator will have access to:

- Permission defines what main features the user will have access to. Mainly ALERTS and or LOGS for basic operator. More advanced users can also manage USERS and GROUPS.
- Prohibitive filters will apply a filter on all information displayed. The filter is applied on data fields. IDMEFv2 attributes for ALERTS and log fields for LOGS

Authorizations can be define at USERS level or GROUPS level.

If you have very few users you can work directly on USERS right, otherwise it is easier to create GROUPS with associated rights and put your users in GROUPS.

#### 2.8.1.1 Users

The Users tab allows operators to manage Concerto GUI users and their authorizations.

![](images/image20.png)

Figure 18 : Users tab

The users list is displayed on the page. From this list, operators having sufficient permissions can access users' profiles, modify their permissions, delete users or create a new user.

To create a new user, click on the Create button. To modify an existing user's profile, click on the user's ID in the table. In both cases, the same form appears.

![](images/image21.png)

Figure 19 : Account information

Table 3: Account information

| Field               | Description                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Login               | login used to authenticate                                                                                                                                                                                                                                                                                                                                                                                                                |
| Name                | Full name                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Email               | Email address                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Language            | GUI language (Default: English)                                                                                                                                                                                                                                                                                                                                                                                                           |
| Theme               | GUI Theme (blue, bright, classic, etc.)                                                                                                                                                                                                                                                                                                                                                                                                   |
| Timezone:           | Timezone of the user to adapt times display. Times are stored in UTC format and tranformed to local timezone when displayed.                                                                                                                                                                                                                                                                                                              |
| Groups              | List of groups the user is included                                                                                                                                                                                                                                                                                                                                                                                                       |
| Prohibitive filters | Prohibitive filters allow administrators to limit access of security information to the user. For example, in a company located in several physical sites, it is possible to use prohibitive filters to prevent users from a site to access security information from another site. A prohibitive filter based on the entityName for instance. Prohibitive filters are particularly useful for MSSP (Managed Security Service Providers). |
| Permission          | limit access to some GUI features. Basic operators should have IDMEFv2 and LOG view access but not USER and GROUP management.                                                                                                                                                                                                                                                                                                             |
| Password            | Sets (or resets) the user password                                                                                                                                                                                                                                                                                                                                                                                                        |

#### 2.8.1.2 Groups

The Groups tab allows operators to manage Concerto GUI user groups.

![](images/image22.png)

Figure 20 : Groups tab

The groups list is displayed on the page. From this list, operators having sufficient permissions can modify and delete groups, as well as create new groups.

![](images/image23.png)

Figure 21 : Group information

To create a new group, click on the Create button. To modify an existing group, click on the group's name in the table. In both cases, the same form appears.

- Group name: Enter the group name;
- Members: Specify the group members. The - and + buttons allow you to delete or add members;
- Prohibitive filter: Associate prohibitive filters to this group. The - and + buttons allow you to delete or add filters;
- Permissions: Define the group permissions. All members of this group have at least the permissions defined here;
- Click on the Save button to save the changes made.

#### 2.8.1.3 Filters

The _Filters_ tab allows operators to create their own advanced filters based on the different data available.

![](images/image24.png)

Figure 22 : Filters tab

The interface is organized as a table. The creation or the edition of a filter occurs through a form.

Filters of the operator are presented as a table. The columns are the following:

- _Name_: Name of the filter. A click on the name opens the filter's edition form;
- _Category_: Category of the filter.
- _Alerts_: Indicates whether the filter concerns alerts or not;
- _Logs_: Indicates whether the filter concerns logs or not;
- _Description_: Description the filter.

Avalable actions :

- _Create_: Opens the creation form of a new filter;
- _Duplicate_: the filter form opens with the same content as the selected filter, but without a name for duplicating it;
- _Delete_: Delete the selected filters.

Filter creation or edition

![](images/image25.png)

Figure 23 : New filter

The filter creation or edition form is organized like this:

- Name: Name of the filter;
- Category: Category of the filter; Categories are created when you name them and kept in the list for later choice.
- Description: Description of the filter;
- Alerts: Sub-form for defining a filter on alerts;
- Logs: Sub-form for defining a filter on logs;

Filter definition form on a data type

The form represents a logical expression. At every imbrication level, you can choose between an AND and an OR operator. This corresponds to the blue button with the dropdown list displayed at each level.

Inside each imbrication level, it is possible to:

- List the logical expressions to match. A logical expression is organized into three blocks: the path on which to validate a value, an operator (equality, regular expression, etc.) and the searched value. The trash icon can be used to delete the unitary logical expression.
- \+ button: Add a new unitary logical expression at the current imbrication level.
- && button: Add a new logical imbrication level.

Note: For each data type, there are some Default paths that make the typing easier. These default paths are described in chapter Default paths.

Click on the Save button to save the changes made.

### 2.8.2 Configuration

TODO

### 2.8.3 Preferences

My account

![](images/image26.png)

Figure 24 : My account preferences

Allows operators to manage their own account information;

# 3 Configuration files

Configuration files are stored in Concerto-SIEM/gui/config/

Those source files are dynamically mounted with files in Concerto-gui container so you can work directly with those files and restart concerto-gui container so that it is taken into account.

## 3.1 Auth.conf

\# ========================= Concerto SIEM Configuration =========================

#

\# This file is a part of the Concerto SIEM configuration files.

\# Purpose: Tune the authentication process.

#

\# -------------------------- Standard authentication ---------------------------

#

\# Use the standard login/password authentication with a session expiration time:

#

\[session loginform\]

expiration: 60

footer: Concerto SIEM \$version

_expiration: The value of the expiration key determines, in minutes, the duration of a session before expiration. Put a high value if you are in testing mode._

_footer: The value of the footer key controls the contents of the page footer. The \$version variable will be replaced by the product version._

#

\# --------------------------- Disable authentication ---------------------------

#

\# Disable Prewikka authentication:

#

# \[session anonymous\]

#

This option will disable authentication.

\# ------------------------------- Users database -------------------------------

#

\# Retrieve Prewikka Users through database.

\# If there is no user with administrative rights defined in the database,

\# the initial user will be created according to these settings:

#

\[auth dbauth\]

initial_admin_user: admin

initial_admin_pass: admin

_Initial id and password is admin / admin_

#

\# List of supported hashing algorithms for passwords, separated by spaces.

\# The first one available on the system will be used.

\# See <http://passlib.readthedocs.io/en/stable/lib/passlib.hash.html>

password_schemes: sha256_crypt

#

\# List of deprecated hashing algorithms for passwords, separated by spaces.

\# Passwords hashed using one of these algorithms will be rehashed

\# when the user next logs in.

deprecated_password_schemes: hex_md5

## 3.2 prewikka.conf

##########################

\# Prewikka configuration

##########################

\[general\]

\# Location of the help server

# help_location: <http://doc.prelude/rst/\${lang}/\${path}>

~~\# Number of heartbeats to analyze in the heartbeat analysis view.~~

~~#heartbeat_count: 30~~

~~\# If the offset between two heartbeats is off by more than the specified~~

~~\# offset (in seconds), the analyzer will be represented as offline.~~

~~#heartbeat_error_margin: 3~~

\# Open external (references, IP lookup, and port lookup) links

\# in a new windows.

external_link_new_window: yes

\# Enables details links (default: no)

enable_details: no

\# Enable error traceback (default: yes)

enable_error_traceback: yes

\# URL to get details about an host

# host_details_url: <http://www.prelude-siem.com/host_details.php>

\# URL to get details about a port

# port_details_url: <http://www.prelude-siem.com/port_details.php>

\# URL to get details about a classification reference

# reference_details_url: <http://www.prelude-siem.com/reference_details.php>

\# When the number of classifications, sources or targets exceeds

\# the defined value, an expansion link will be provided to look up

\# the remaining entries.

#

\# max_aggregated_source: 3

\# max_aggregated_target: 3

\# max_aggregated_classification: 10

\# Asynchronous DNS resolution (require twisted.names and twisted.internet)

#

\# While rendering view containing address scheduled for asynchronous

\# DNS resolution, it is possible that the rendering terminate too fast

\# for all DNS requests to complete.

#

\# The dns_max_delay setting determine Prewikka behavior:

\# - \[-1\] No DNS resolution is performed.

\# - \[0\] Do not wait, immediatly send results to the client.

\# - \[x\] Wait at most x seconds, then send results to the client.

#

\# dns_max_delay: 0

\# Default locale to use (default is English)

\# The supported locales are: de_DE, en_GB, es_ES, fr_FR, it_IT, pl_PL, pt_BR, ru_RU

#

\# default_locale: en_GB

\# Default theme to use (default is cs)

\# The supported themes are: blue, bright, classic, cs, dark, green, yellow

#

default_theme: s4so

\# Default timezone to use (default is the local timezone)

\# The supported timezones follow the IANA naming convention,

\# for instance: UTC, Africa/Abidjan, Europe/Zurich...

#

default_timezone: UTC

geoip_database: /var/lib/logstash/ti/GeoLite2-City.mmdb

\# Default encoding to use (default is UTF8):

\# encoding: utf8

\# Public path to Prewikka in case the application is being served

\# through a reverse proxy, including any necessary port information.

\# reverse_path: <http://example.com/proxied/prewikka/>

\[interface\]

# Software name displayed in the top left corner (displays logo if not defined)

\# software: Prelude

\# Webpage title

\# browser_title: Prelude

\# Path to the file defining the menu entries order:

\# menu_order: menu.yml

software: &lt;img src="prewikka/images/S4SOC-logo.png" alt="S4SOC" /&gt;

browser_title: S4SOC

############################

\# Customizable search pages

############################

\# Define additional fields to be displayed in search pages

\[datasearch alert\]

\# extra_fields: alert.source.user.user_id.name, alert.target.user.user_id.name

extra_fields: idmefv2.target.location

\# \[datasearch heartbeat\]

\# extra_fields: heartbeat.messageid

#####################

\# Customizable links

#####################

\# Define custom links and paths for which these links may be displayed

\# \[url host\]

\# paths: alert.source.node.address.address, alert.target.node.address.address

\# label: <http://url?host=\$value>

\# \[url classification\]

\# paths: alert.classification.text

\# label: <http://url?classification=\$value>

\# \[url time\]

\# paths: alert.create_time

\# label: <http://url?time=\$value>

############

\# Databases

############

\# Events DB

\[idmef_database\]

\# type: pgsql | mysql | sqlite3

\# For sqlite, add

\# file: /path/to/your/sqlite_database

#

type: pgsql

host: localhost

user: prelude

pass: prelude

name: prelude

\# Prewikka DB

\[database\]

type: pgsql

host: postgres

user: prelude

pass: prelude

name: prewikka

##########

\# Logging

##########

\# - You can activate several log section.

\# - Log level might be set to all/debug, info, warning, error, critical.

\# If unspecified, the default level is "warning".

\[log stderr\]

level: all

\[log file\]

level: all

file: /tmp/prewikka.log

# \[log syslog\]

# level: info

\# \[log nteventlog\]

\# level: info

\# \[log smtp\]

\# level: warning

\# host: mail.domain.com

\# from: user@address

\# to: recipient1@address, recipient2@address, recipientN@address

\# subject: Subject to use

############

\# Cron jobs

############

\# Define parameters for different cron jobs.

\# Cron jobs must be enabled from the GUI to be executed.

\# Periodic alert deletion

\# \[cron alert\]

#

\# Minimal age in days for alerts to be deleted (default is not to delete alerts)

\# age: 30

#

\# It is also possible to define this value per severity (default is to use the age above):

\# high: 365

\# medium: 90

\# low: 30

\# info: 7

\# Periodic heartbeat deletion

\# \[cron heartbeat\]

#

\# Minimal age in days for heartbeats to be deleted (default is not to delete heartbeats)

\# age: 7

\# Periodic search history entries deletion

\# \[cron search_history\]

#

\# Maximal number of entries per user to be kept (default is 10)

\# size: 10

\[include\]

conf.d/\*.conf

## 3.3 menu.yml

\# ========================= Prelude SIEM Configuration =========================

#

\# This file is a part of the Prelude SIEM configurations files.

\# Purpose: Tune the main and sub menus.

#

\# ------------------------------------ Menu ------------------------------------

#

\# Specify the section order in the upper menu:

\# - All the icons available are here (v4.5): <http://fontawesome.io/icons/>

#

\- name: ALERT

icon: exclamation-triangle

categories:

\- sections:

\- name: Alerts

expand: true

tabs:

\- Alerts

\- Aggregated alerts

\- name: ANALYSE

icon: bar-chart

categories:

\- sections:

\- name: Statistics

expand: true

tabs:

\- Alerts

\- name: Phone map

tabs:

\- Phone map

\- name: ARCHIVE

icon: database

categories:

\- name: Events

sections:

\- name: Logs

tabs:

\- Logs

\- Aggregated logs

\- name: ADMIN

icon: sliders

categories:

\- sections:

\- name: Access control

expand: true

tabs:

\- Users

\- Groups

\- name: Configuration

tabs:

\- Scheduling

\- name: Preferences

expand: true

tabs:

\- My account

\- Filters

\- icon: question

default: true

categories:

\- sections:

\- name: Apps

tabs:

\- Apps

## 3.4 idmefv2.conf

\# ========================= Prelude SIEM Configuration =========================

#

\# This file is a part of the Prelude SIEM configurations files.

\# Purpose: Tune the way IDMEFv2 data is retrieved from an ElasticSearch

\# instance.

#

\# ----------------------------------- IODEF ------------------------------------

#

\# The section below defines a mapping between the fields recognized by Prelude

\# and the fields defined in the IDMEFv2 index/indices of the ElasticSearch cluster.

#

\# Fields must only use alphanumeric chars, "\_" or "-" and must not starts with "-".

#

\# The first value is the field used during regular searches.

\# The second value is the field used for aggregation.

\# If omitted, it defaults to the first value.

#

\[elasticsearch idmefv2\]

es_url: <http://es01:9200/alerts>

es_user: elastic

es_pass: elastic

es_type: idmefv2

\# Time format expected by ElasticSearch (default is to use ISO formatting)

\# Special "@" value that formats the dates/times into UNIX timestamps

# es_timeformat: %Y-%m-%d %H:%M:%S

\# Fields:

version: Version, Version.keyword

id: ID, ID.keyword

entityid: EntityId, EntityId.keyword

entityname: EntityName, EntityName.keyword

entitysector: EntitySector(\*), EntitySector(\*).keyword

organisationname: OrganisationName, OrganisationName.keyword

organisationid: OrganisationId, OrganisationId.keyword

type: Type(\*), Type(\*).keyword

category: Category(\*), Category(\*).keyword

ext_category: ext-Category(\*), ext-Category(\*).keyword

cause: Cause, Cause.keyword

description: Description, Description.keyword

status: Status(\*), Status(\*).keyword

priority: Priority, Priority.keyword

confidence: Confidence, Confidence.keyword

note: Note, Note.keyword

create_time: CreateTime

start_time: StartTime

end_time: EndTime

report_time: ReportTime

alt_names: AltNames(\*), AltNames(\*).keyword

alt_category: AltCategory(\*), AltCategory(\*).keyword

reference: Ref(\*), Ref(\*).keyword

correl_id: CorrelID(\*), CorrelID(\*).keyword

aggr_condition: AggrCondition(\*), AggrCondition(\*).keyword

pred_id: PredID(\*), PredID(\*).keyword

rel_id: RelID(\*), RelID(\*).keyword

analyzer.id: Analyzer.ID, Analyzer.ID.keyword

analyzer.ip: Analyzer.IP, Analyzer.IP.keyword

analyzer.name: Analyzer.Name, Analyzer.Name.keyword

analyzer.hostname: Analyzer.Hostname, Analyzer.Hostname.keyword

analyzer.model: Analyzer.Model, Analyzer.Model.keyword

analyzer.category: Analyzer.Category(\*), Analyzer.Category(\*).keyword

analyzer.ext_category: Analyzer.ext-Category(\*), Analyzer.ext-Category(\*), keyword

analyzer.data: Analyzer.Data(\*), Analyzer.Data(\*).keyword

analyzer.ext_data: Analyzer.ext-Data(\*), Analyzer.ext-Data(\*).keyword

analyzer.method: Analyzer.Method(\*), Analyzer.Method(\*).keyword

analyzer.ext_method: Analyzer.ext-Method(\*), Analyzer.ext-Method(\*).keyword

analyzer.geolocation: Analyzer.GeoLocation, Analyzer.GeoLocation.keyword

analyzer.un_location: Analyzer.UnLocation, Analyzer.UnLocation.keyword

analyzer.location: Analyzer.Location, Analyzer.Location.keyword

sensor.id: Sensor(\*).ID, Sensor(\*).ID.keyword

sensor.ip: Sensor(\*).IP, Sensor(\*).IP.keyword

sensor.name: Sensor(\*).Name, Sensor(\*).Name.keyword

sensor.hostname: Sensor(\*).Hostname, Sensor(\*).Hostname.keyword

sensor.model: Sensor(\*).Model, Sensor(\*).Model.keyword

sensor.geolocation: Sensor(\*).GeoLocation, Sensor(\*).GeoLocation.keyword

sensor.un_location: Sensor(\*).UnLocation, Sensor(\*).UnLocation.keyword

sensor.location: Sensor(\*).Location, Sensor(\*).Location.keyword

sensor.capture_zone: Sensor(\*).CaptureZone, Sensor(\*).CaptureZone.keyword

source.id: Source(\*).ID, Source(\*).ID.keyword

source.ip: Source(\*).IP, Source(\*).IP.keyword

source.hostname: Source(\*).Hostname, Source(\*).Hostname.keyword

source.note: Source(\*).Note, Source(\*).Note.keyword

source.ti: Source(\*).TI, Source(\*).TI.keyword

source.user: Source(\*).User, Source(\*).User.keyword

source.email: Source(\*).Email, Source(\*).Email.keyword

source.protocol: Source(\*).Protocol, Source(\*).Protocol.keyword

source.category: Source(\*).Category(\*), Source(\*).Category(\*).keyword

source.port: Source(\*).Port

source.geolocation: Source(\*).GeoLocation, Source(\*).GeoLocation.keyword

source.un_location: Source(\*).UnLocation, Source(\*).UnLocation.keyword

source.location: Source(\*).Location, Source(\*).Location.keyword

source.attachment: Source(\*).Attachment(\*)

target.id: Target(\*).ID, Target(\*).ID.keyword

target.ip: Target(\*).IP, Target(\*).IP.keyword

target.hostname: Target(\*).Hostname, Target(\*).Hostname.keyword

target.note: Target(\*).Note, Target(\*).Note.keyword

target.service: Target(\*).Service, Target(\*).Service.keyword

target.user: Target(\*).User, Target(\*).User.keyword

target.category: Target(\*).Category(\*), Target(\*).Category(\*).keyword

target.email: Target(\*).Email, Target(\*).Email.keyword

target.port: Target(\*).Port

target.geolocation: Target(\*).GeoLocation, Target(\*).GeoLocation.keyword

target.un_location: Target(\*).UnLocation, Target(\*).UnLocation.keyword

target.location: Target(\*).Location, Target(\*).Location.keyword

target.attachment: Target(\*).Attachment(\*)

attachment.name: Attachment(\*).Name, Attachment(\*).Name.keyword

attachment.file_name: Attachment(\*).FileName, Attachment(\*).FileName,keyword

attachment.hash: Attachment(\*).Hash, Attachment(\*).Hash.keyword

attachment.size: Attachment(\*).Size, Attachment(\*).Size.keyword

attachment.reference: Attachment(\*).Ref(\*), Attachment(\*).Ref(\*).keyword

attachment.external_uri: Attachment(\*).ExternalURI(\*), Attachment(\*).ExternalURI(\*).keyword

attachment.note: Attachment(\*).Note, Attachment(\*).Note.keyword

attachment.content_type: Attachment(\*).ContentType, Attachment(\*).ContentType.keyword

attachment.content_encoding: Attachment(\*).ContentEncoding, Attachment(\*).ContentEncoding.keyword

attachment.content: Attachment(\*).Content, Attachment(\*).Content.keyword

## 3.5 logs.conf

\# ========================= Prelude SIEM Configuration =========================

#

\# This file is a part of the Prelude SIEM configuration files.

\# Purpose: Tune the way of retrieving the logs data from an Elasticsearch

\# instance.

#

\# ------------------------------------ Logs ------------------------------------

#

\# The section below defines a mapping between the fields recognized by Prelude

\# and the fields defined in the logs index(es) of the Elasticsearch cluster.

#

\# Fields must only use alphanumeric chars, "\_" or "-" and must not start with "-".

#

\# The first value is the field used during regular searches.

\# The second value is the field used for aggregation.

\# If omitted, it defaults to the first value.

#

\[elasticsearch logs\]

es_url: <http://es01:9200/logs>

es_user: elastic

es_pass: elastic

es_type: log

#

\# Time format expected by Elasticsearch (default is to use ISO formatting)

\# Special "@" value that formats the dates/times into UNIX timestamps

# es_timeformat: %Y-%m-%d %H:%M:%S

#

\# Default field to use when typing in the search bar

default_field: message

#

\# Fields:

# program: syslog_program, syslog_program.raw

# host: syslog_hostname, syslog_hostname.raw

# message: syslog_message

# timestamp: @timestamp

\# Common fields

timestamp: @timestamp

received: event.created

source: host.ip, host.ip.keyword

host: host.hostname, host.hostname.keyword

program: event.provider, event.provider.keyword

service: service.type, service.type.keyword

pid: process.pid

message: message

raw_message: event.original

length: labels.original_length

\# Elastic beats

agent.type: agent.type

agent.version: agent.version

outcome: event.outcome

\# SNMP Traps

source: source.ip

transport: network.transport

version: SNMP.version

MIB: SNMP.trap.mib

name: SNMP.trap.name

OID: SNMP.trap.oid

variables: SNMP.variables

################# END OF DOCUMENTS #############