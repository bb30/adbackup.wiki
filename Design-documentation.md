# Structure
* [Abstract](#abstract)
* [Project Idea](#project-idea)
* [Design / Structure](#design--structure)
* [Tests & CI](#tests--ci)
* [Deployment](#deployment)
* [Difficulties and Limitations](#difficulties-and-limitations)
* [Conclusion](#conclusion)

# Abstract
This project was develop by [Julian Raufelder](https://www.github.com/SailReal) and [Jonas Reinwald](https://www.github.com/DonatJR) as an assignment in the context of the lecture [PiR (Programmieren in Rust - Programming in Rust)](https://moodle.htwg-konstanz.de/moodle/course/info.php?id=3159&lang=en "course summary"), held by [Professor Mächtel](https://www.htwg-konstanz.de/en/the-university/departments/computer-science/orga/professoren/maechtel/) at the [University of Applied Science in Constance](https://www.htwg-konstanz.de/en/). The goal was to give students the chance to get a better understanding of a new programming language (Rust) and to help them understand how to collaboratively work on an open source team project.

This repository aims to provide a cross-plattform backup solution for android phones with a small (and in the future hopefully growing) but robust set of features for the rust community. Meanwhile, the goal of this wiki page is to provide insight into the design thoughts, the development process and the difficulties we were having along the way.

A packaged version of this code can be found on [![Crates.io](https://crates.io/crates/adbackup). More information about the usage can be found in the [readme](https://github.com/DonatJR/adbackup/blob/master/README.md).

# Project Idea
The main reason why we started developing `adbackup` is, that we are using android phones and really like to backing up our stuff but in the android area, we didn't find any tool, that fits our requirements:
* recoveries: e.g. [TWRP](https://twrp.me/about/) but they doesn't have the ability to backup data storage. Furthermore installing a recovery to make backups isn't that convenient, especially for the community.
* android apps: There are a few android apps e.g. [Titanium Backup](https://play.google.com/store/apps/details?id=com.keramidas.TitaniumBackup&hl=de) but they are all running in it's own sandbox. Such an app can only backup its own content and the shared stuff like photos etc (without root access). Rooting the phone for creating backups is for the most people in the community not imaginable.
* adb: using `adb` directly is kind a hassle. There are a few scripts or simple tools out (Windows only) e.g. [Ultimate Backup Tool](http://www.chip.de/downloads/Ultimate-Backup-Tool_57371685.html) which can create backups but the data management behind like incremental backups etc. isn't implemented.

So we decided to write our own MIT-licensed incremental backup tool using `adb` and the simple backup mechanism of android. Furthermore we are willing to provide a side-channel for pulling or pushing (optional transparently without inserting the data to the backup database) directories directly from or to the android device.

# Design / Structure
The crate has several features which can be invoked either programmatically or by specifying the respective keywords when using the cli tool. This also reveals the first notable design decision: We split our work into a module / library part and a cli part. The cli part is a thin wrapper around our module - it basically only handles user interaction on the console (parsing params, printing help, ...) and uses the module part itself to carry out any real work. There are a few reasons for providing not just the module but also the cli wrapper:
* Users can start using the crate quickly and test out features before integrating it into their own work
* People without programming experience (i.e. people wo would not be able to use the module part of the crate) should be able to benefit from our work
* Implementing it as a thin wrapper is a good test for our module API and gives us valuable feedback (shortcomings, awkward usage) about it

The module part is where most of the work went into, it currently (v0.5.0) has the following sub-modules / features:
* adb_command: Building and executing calls to `adb`, the tool used to interact with the android phone(s).
* backup: Building and executing backup commands (full backup with apps and optionally their apks, shared storaage, and system apps or just individual apps) and getting a list of apps installed on a phone is done here. Uses adb_command.
* database 
  * management: Handles connections with device specific databases and the insertion / retrieval of data. 
  * migration: Used to ensure our databases are in a valid state (have the correct version) and to migrate databases from an older version to the current one.
* devices: Generates a list of all attached android devices and information about them. Uses adb_command.
* file_transfer: Can pull or push single files and directories from / to a device. Uses adb_command.
* lib: Central API interface of the module. Uses all other sub-modules listed here and evaluates their return values / potential errors.
* logging: Configuration for the logging mechanism. Used at the initialization of the module.
* restore: Counterpart to `backup`, restores android backups to the device. Used adb_command.

## Dependencies
* [clap](https://github.com/kbknapp/clap-rs): Used for specifying and handling all command line parameters.
* [failure](https://github.com/withoutboats/failure): 
* [fern](https://github.com/daboross/fern): A logging framework which we have configured to log to a file when being used as a dependency of another rust project and to the console (stdout) when being invoked from our cli tool.
* [rusqlite](https://github.com/jgallagher/rusqlite): Rustqlite offers bindings for SQLite (with an instance of a native SQLite client already bundled within). We use it to store complete backups (and in the future single files) in a SQLite database for easier access and centralized safekeeping of all data. 

# Tests & CI
Especially a backup suite have to to be as reliable as possible. A high test coverage is essential to proof the quality of the code. With this mindset we started developing `adbackup`, put on Travis (Linux & macOS) and Appveyour (Windows) for continuous integration to build the program and to execute our tests on every commit.  
The main idea was it to split our tests into three different categories: 
* unit: directly in the source file. Used to test unit based the functions
* integration: Tests are placed in a separate file. Test the functionality of `adbackup` from inside but with a greater view than an unit e.g. call the backup command and check the result.
* blackbox: Also here, all tests are placed in a separate file. Using rusts `Command` API to execute the possible commands of `adbackup` and check the results.

Most of the integration- and blackbox- and also allot of unit-test require the presence of a android device. We already used in other projects an android emulator for executing tests, local and on Travis but only while building an android application.  
While starting developing `adbackup`, we come across a problem using travis and Appveyor in combination with such an emulator: 
> At the moment it is not possible to start an android emulator on appveyor in general and on Travis only, if the project target is Android. On the other side, travis doesn't support multy targets right now so if we choose android, we can not build rust applications.
It is realy sad that it is not possible with this setting, to execute all adbackup commands and check the results withoud having an Android device on the server side.

We decided to write unit tests for functions, where no emulator is involved or where we can mock the response/data from the device. For all other tests that depend on an android devices, we created an issue to periodically check, if Travis and Appveyor will fix the limitations and as soon as that happens, we will tighten up the missing tests: https://github.com/DonatJR/adbackup/issues/20

# Deployment
`adbackup` is available on [crates.io](https://crates.io/crates/adbackup) and as soon as we have an first release version [1.0.0](https://github.com/DonatJR/adbackup/milestone/2), we will host the binaries for each version and operation system in this repository on github: [releases](https://github.com/DonatJR/adbackup/releases)

# Difficulties and Limitations
A good backup solution has to provide incremental backups. We wanted to implement this feature from the get-go, but a few rather unfortunate issues encountered during development prevented us from doing so:

1. The backup created by android phones / adb is encrypted with AES/CBC/PKCS5Padding for which we need a respective decryption method. We could not find an actively developed rust crypto crate which offers this functionality (but the [ring crate](https://github.com/briansmith/ring) might soon be able to, see: https://github.com/briansmith/ring/issues/573 & https://github.com/briansmith/ring/issues/588). This forced us to rely on a third party java tool, the [Android Backup Extractor](https://github.com/nelenkov/android-backup-extractor/), to handle the decryption of the backup, which in turn meant potential users would have to download or build an executable of the extractor and also download the [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) if they were not yet running Java 9. 
1. Once decrypted an android backup is basically a tar-archive. To extract these archives we wanted to use the [tar-rs create](https://github.com/alexcrichton/tar-rs). Unfortunately, the android archives could contain files with file names which are not valid for every operating system `adbackup` is intended to run on (e.g. `:` on Windows). This results in a few non-extractable files for every backup and in turn could lead to corrupted data when restoring the (incomplete) backup if these files were essential for certain apps or the entire system to run.
To circumvent this in the future we either need to find a crate which can replace / map invalid file name characters when extracting files from archives or request / implement this feature in the `tar-rs` crate.

## Experimental branch
On its own, the first issue would be bad enough, but combined with the second, more severe point we could not in good conscience publish the crate with the incremental backup feature enabled. As a compromise and because we didn't just want to delete code which could become useful in the near future we decided to create an `experimental-features`-branch (https://github.com/DonatJR/adbackup/tree/experimental-features).

We intend to run this branch in parallel with `develop` and host all as of yet unstable features / code snippets on or under it.

# Review
The development process was fun and insightful and provided us with a lot of experience of both rust and the design of a library / crate. The latter is especially true, as we invested a lot of time into thinking about our technical design & its implementation and into the research required for arriving at a (hopefully) sound result.

There were a few struggles with the rust compiler as it is so, so strict about allowing just about anything, but we still see this as a good thing as it always results in a better product in the end.

The fact there is such a big setup process required to use `adbackup` is something we don't like at all but which cannot be helped in the current android ecosystem. We will try to improve this or find workarounds to get users started even faster.

# Outlook
Incremental backups have a high priority for us and we hope to get them working really soon. We intend to actively work with the rust community (mainly the ring and tar-rs crates) to get the respective requirements for this to work and would of course also appreciate any involvment of the community on `adbackup` (pointing out issues, suggest new features, ...).

Also, we do want to develop a GUI at some point and maybe assess a few different rust GUI crates / libraries while we are at it.
