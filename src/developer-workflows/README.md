# Developer Workflows


## On demand clearing of NGinx cache

* Access the `nginx` container:
```shell
sudo docker compose exec nginx sh
```

* Delete all the files in cache:
```shell
rm -rf /var/cache/nginx/*
```

* Delete the terminal by pressing the `Delete` button.


## Synchronize the top items of the bibliography from zotero.org to local machine

The scope of this workflow is to create a Git repository for the bibliography.

* Install Zotero on the local machine (see [Installation Instructions](https://zotero.org/support/installation)).

* In order to use [Zotero Local API](https://zotero.org/support/dev/web_api/v3/local_api), enable it in Zotero’s preferences (Settings → Advanced → "Allow other applications on this computer to communicate with Zotero").

* To export the top level items, run the below shell instruction. As it is written in Zotero documentation, the "[r]esults are not paginated by default. The local API will return the full set of matching objects in one response, since nothing has to be transferred over the network.". The output format is JSON, as the export to TEI format is done with errors (keep Zotero opem while doing this export).
```shell
curl -o ./data/top-items.json http://localhost:23119/api/groups/358366/items/top

curl -o ./data/top-items.xml http://localhost:23119/api/groups/358366/items/top?format=tei


```

* Convert the top items from JSON format to TEI format, by using [jaq](https://github.com/01mf02/jaq), with the following command:
```shell

```


## How to synchronize eXist-db collections to Git repositories

* Clone the Git repository in a convenient folder, let us say to `/home/claudius/_sync/DillmannData`.

* In case eXist-db cannot save files in the repository folder, provide it enough permissions with:
```shell
chmod ugo+rwx /home/claudius/_sync/DillmannData
```

* For eXist before 5.4.0, the XQuery script for synchronizing the data is:
```xquery
xquery version "3.1";

let $process_execution_options := 
    <option>
        <workingDir>/media/add/exist/exist2/_sync/DillmannData/</workingDir>
    </option>
                
return
    (
        file:sync("/db/system/security/exist", "/media/add/exist/exist2/_sync/security", ()),
        file:sync("/db/apps/DillmannData", "/media/add/exist/exist2/_sync/DillmannData", ()),
        process:execute(("rsync", "-avhn", "--delete", "/media/add/exist/exist2/_sync/DillmannData/", "/home/claudius/_sync/DillmannData/data/"), $process_execution_options)
    )
```
> For `DillmannData` repository, the synchronization is only with the `data` subfolder, in order to preserve the rest of the files located in the root of the repository.

* For eXist 5.4.0+, the XQuery script for synchronizing the data is:
```xquery
xquery version "3.1";

file:sync("/db/apps/DillmannData", "/home/claudius/_sync/DillmannData/data/", map {
    "prune": true(),
    "excludes": (".*")
})
```
> For `DillmannData` repository, the synchronization is only with the `data` subfolder, in order to preserve the rest of the files located in the root of the repository.
> For cleaning the Git repository on the prod server:
```shell
git clean -df && git checkout -- .
```


## How to migrate BetaMasaHeft to the new server

For when the current test server with be switched to be the production server, the following steps are to be taken (during switching, the current production server has not to be used by editors):

* Making sure that the images are served.

* Making sure RDF is served.

* Daily automatic builds as described here https://github.com/BetaMasaheft/BetMas/issues/196 so that no manual intervention is needed to ensure that the most recent data is served – scheduling has not been implemented yet.

* Once all is 100% working at the new instance COMPARE ALL expanded/REPO/new directories to make sure all recently created records in the app on prod also exist on github.

* Provide the DNS switch or rather redirect from current to new and merge the Guidelines branch as described and the other points listed by Duncan.

## Things to do after the migration to the new server

* Making sure that SPARQL delivers search results.

* After one stable release and round of testing you can retire the deprecated legacy title-oracle path and run the final `expanded` `collection.xconf` cleanup.

* **Retire deprecated gitsync** should not go live on the new instance.

* Merge `guidelinesApp#6` and switch to `master` (`BetMas#265`) . Once the App PR is merged, guidelines will stop working on betamasaheft.eu<http://betamasaheft.eu> <http://betamasaheft.eu/> because of the active gitsync. This is a coordination and timing task, the code is ready and tested.

> What is below was valid:
* Get the latest id-s for all the document types, from [https://betamasaheft.eu:8080/exist/apps/expanded](https://betamasaheft.eu:8080/exist/apps/expanded) and update the counters of the `betmas-id-manager` service.

* Get the latest user accounts and groups, by using the following XQuery script (the script was provided by Martin and updated by me to archive also the user groups), and add them to the `eXist-db` service (these XML files should never be modified by hand):

```xquery
xquery version "3.1";

import module namespace compression = "http://exist-db.org/xquery/compression";
import module namespace xmldb = "http://exist-db.org/xquery/xmldb";

let $users-zip :=
    compression:zip(
        xs:anyURI("/db/system/security/exist/accounts"),
        true(),                  (: preserve hierarchy :)
        "/db/system/exist"    (: strip prefix -> entries become "accounts/user.xml" :)
    )
let $groups-zip :=
    compression:zip(
        xs:anyURI("/db/system/security/exist/groups"),
        true(),                  (: preserve hierarchy :)
        "/db/system/exist"    (: strip prefix -> entries become "groups/group.xml" :)
    )
    return (
        xmldb:store("/db", "users-backup.zip", $users-zip, "application/zip"),
        xmldb:store("/db", "groups-backup.zip", $groups-zip, "application/zip")
    )
```

* Get the latest Dillman data (folders `new` and `new-1`, and the `next-id.xml` file), and update its GitHub repository.

* Trigger the expansion of the data, by using the [re-expand GitHub action](https://github.com/BetaMasaheft/expanded/actions/workflows/re-expand.yml). During the expansion of data, no updates of the data should happen, so no approvals of new pull requests (this is because the expanded data will not correspond anymore to the data in the `expanded` Git repository).

* Disable the web hooks and remove gitsync [dead-code removal legacy gitsync](https://github.com/BetaMasaheft/BetMas/issues/155).

* Komodo, based upon [this Docker compose file](https://github.com/BetaMasaheft/BetMas/blob/master/docker-compose.yml), will deploy everything.

* ??Enable the webhooks.


## Interact with an eXist running container

```shell
# Using java syntax on a running eXist-db instances
docker exec exist java org.exist.start.Main client --no-gui --xpath "system:get-version()"

# Interacting with the JVM
docker exec exist java -version
```

## Pipeline for building

```mermaid
flowchart LR
  A["1. re-expand<br/>push_to_main=true"] --> B["expanded/main commit"]
  B --> C["2. build-data<br/>betmas-data:latest"]
  C --> D["3. app image<br/>betamasaheft:release-expanded"]
  D --> E["Komodo pull ~03:00"]
```

| Step | Workflow | Package / output | Time currently needed|
|------|----------|------------------|-------------|
| 0 | [biblio](https://github.com/BetaMasaheft/bibliography/actions/workflows/re-export.yml) | updated EthioStudies.xml | 20 min + 3 hrs | 
| 1 | [re-expand](https://github.com/BetaMasaheft/expanded/actions/workflows/re-expand.yml) | commit on `expanded/main` (+ notify) | 6 hrs |
| 2 | [build-data](https://github.com/BetaMasaheft/BetMas/actions/workflows/build-data.yml) | `ghcr.io/betamasaheft/betmas-data` | 4 hrs |
| 3 | [docker-build](https://github.com/BetaMasaheft/BetMas/actions/workflows/docker-build.yml) | `ghcr.io/betamasaheft/betamasaheft` (`release-expanded`) | 45 min |
|  |  |  | 11 hrs |

Infra pulls **`betamasaheft`**, not `betmas-data` alone. A new data base does **not** publish a new app package by itself — after data finishes, either something lands on BetMas `master` (Format Check → app build) or dispatch the app workflow manually.

## Operator checklist

1. Dispatch re-expand from **`main`**, collection empty.
2. Tick **push_to_main** (commit). Leave `allow_partial_assemble` / `missing_only` off.
3. Wait for a new commit on [expanded/main](https://github.com/BetaMasaheft/expanded/commits/main/).
4. Watch build-data start (`expanded-updated`).
5. When green, confirm a new **`betamasaheft`** package (manual app dispatch if none started).
6. Next 03:00 pull picks it up. End-to-end is usually several hours.

## Checkboxes

- **push_to_main** — required for commit + data rebuild. Off = dry-run only.
- **force** — re-expand every shard even when `provenance.json` already matches image pins. Still expands **from the app image**, not live GitHub TEI. Ignore for a normal refresh. Ignored if `collection` is set.
- **missing_only** — only absent directories. **allow_partial_assemble** — dry-run/recovery; blocks push. **collection** — pilot one path.


## Set up a virtual machine

The configuration files are as follows: [Nginx](https://github.com/BetaMasaheft/jinntec/tree/main/nginx), and  [eXist-db](https://github.com/BetaMasaheft/jinntec/blob/main/etc/conf.xml).

Ideally, all the software needed is installed as Docker containers.

### TBD: Load balancer service

With HA Proxy.


### Nginx

We need a custom made image, with these [configuration files](https://github.com/BetaMasaheft/jinntec/tree/main/nginx). See [https://hub.docker.com/search?q=nginx](https://hub.docker.com/search?q=nginx) for a base image.


### eXist db

Pull the image and run the container:

```bash
sudo docker pull ghcr.io/betamasaheft/betamasaheft:release-expanded

sudo docker run -dit -p 8080:8080 -p 8443:8443 --name betamasa ghcr.io/betamasaheft/betamasaheft:release-expanded
```

  > We have to make sure that the image contains the `conf.xml` located at [https://github.com/BetaMasaheft/jinntec/blob/main/etc/conf.xml](https://github.com/BetaMasaheft/jinntec/blob/main/etc/conf.xml).


### CollateX service

```bash
sudo docker pull ghcr.io/betamasaheft/collatex-service

sudo docker run -dit -p 8080:8080 -p 8443:8443 --name collatex-service docker pull ghcr.io/betamasaheft/collatex-service
```

### IIIF service

```bash
sudo docker pull iipsrv/iipsrv

sudo docker run -it -p 9000:9000 -p 8080:80 -v /home/images/:/images iipsrv/iipsrv
```

### SPARQL service

The current workflow for providing the data for this service is as follows (the future workflow is below):

* The service picks the latest archive from the folder for backup of the eXist DB.

* The service converts the TEI files to RDF/XML files.

* The service converts the RDF/XML files to Turtle files.

* The service restores the database of the SPARQL endpoint.


The data for this service is periodically updated as follows:

* The service picks the latest archive from the Docker volume for backup of the eXist container.

* The service converts the TEI files to Turtle files.

* The service restores the database of the SPARQL endpoint.


### TBD: Counter service


### TBD: Expansion service


### TBD: Testing service

Consider [betmas-e2e](https://github.com/BetaMasaheft/betmas-e2e).


### Backup and restore service

Such service is provided by Komodo, see [Backup and Restore](https://komo.do/docs/setup/backup).



### =======================

### Loading the data

#### The XML data

#### The images

#### The RDF data


## Clear the Nginx cache

```shell
#!/bin/bash
sudo service nginx stop
sudo rm -rf /var/cache/nginx/*
sudo service nginx start
exit 0;
```


<!-- This is no longer true -->
Most data is on GitHub, except expanded data, lists and Dillmann

### Loading application

 * Take the apps from latest production. there might have been changes
   * Use eXide Application/Download app for the following items:
	 * /db/apps/BetMas
	 * /db/apps/BetMasApi
	 * /db/apps/BetMasService
	 * /db/apps/BetMasWeb
	 * /db/apps/DillmannData
	 * /db/apps/EthioStudies
	 * /db/apps/alpheiosannotations
	 * /db/apps/gez-en
	 * /db/apps/guidelines
	 * /db/apps/lists
	 * /db/apps/parser
   * Extract and place into [BetMas](https://github.com/BetaMasaheft/BetMas)
   * Rebase fixing commits over it: [BetMas#exist-6.x](https://github.com/BetaMasaheft/BetMas/tree/exist-6.x)
 * Deploy the apps
     * Tuttle
 	 * BetMas
	 * BetMasApi
	 * BetMasService
	 * BetMasWeb
	 * BetMasInit
	 * EthioStudies
	 * alpheiosannotations
	 * DillmannData
	 * Dillmann
	 * Schema
	 * guidelines (data)
	 * guidelinesApp
	 * lists
	 * parser

 * Update app url
   * edit /db/apps/BetMasWeb/modules/loc.xqm to read the correct app url
 * Register RestXQ stuff:
   * call `/db/apps/BetMasService/modules/registerRESTXQ.xql`
   * <...>/exist/apps/BetMasService/modules/registerRESTXQ.xql

### Loading data

Take and deploy from GitHub:

 * [authority-files](https://github.com/BetaMasaheft/authority-files)
 * [corpora](https://github.com/BetaMasaheft/corpora)
 * [institutions](https://github.com/BetaMasaheft/institutions)
 * [manuscripts](https://github.com/BetaMasaheft/manuscripts)
 * [narratives](https://github.com/BetaMasaheft/narrative)
 * [persons](https://github.com/BetaMasaheft/persons)
 * [places](https://github.com/BetaMasaheft/places)
 * [studies](https://github.com/BetaMasaheft/studies)
 * [works](https://github.com/BetaMasaheft/works)

**Chojnacki does not seem to be used in the end!** VERIFY THO


### Install additional things

* At least https://iipimage.sourceforge.io/ is used in production now to host IIIF images

### Loading expanded content

Expanded content is too large to download through the normal way. Instead, it needs to be downloaded through exide. This XQuery script can do that:

```xquery
xquery version "3.1";

let $file-system-target-base-directory :=
    '/media/add/expanded-data-dump'
let $source-collection := '/db/apps/expanded'
for $doc in collection($source-collection)
let $target :=
    (: Put the files into a corresponding directory in the file system :)
    concat($file-system-target-base-directory, replace(base-uri($doc), '/', '\\'))
return
    file:serialize($doc, $target, ("omit-xml-declaration=yes", "indent=yes", "expand-xinclude=false"))
```

After that, rsync it to local:

```
scp -r ***@betamasaheft2.aai.uni-hamburg.de:/media/add/expanded-data-dump/expanded-data-dump .
```

Finally deploy it:

```
deploy-expanded.sh
```

### Indexing

Touch /db/apps/expanded/collection.xconf

## Permissions

Fix the permissons for everything in `/db/apps/lists`. They need to be world-writable.


## To analyze what is below ================================================

#### Local Build

To build the image locally, you'll need a GitHub Personal Access Token (PAT) with access to the private `expanded` repository:

```bash
# Build with BuildKit and secret for private repo access
# The EXISTDB_VERSION build arg defaults to 6.4.0
DOCKER_BUILDKIT=1 docker build \
  --build-arg EXISTDB_VERSION=6.4.0 \
  --secret id=github_token,env=GITHUB_TOKEN \
  -t ghcr.io/betamasaheft/betamasaheft:6.4.0-manuscript-expanded \
  .
```

To build with a different eXist-db version:
```bash
DOCKER_BUILDKIT=1 docker build \
  --build-arg EXISTDB_VERSION=6.5.0 \
  --secret id=github_token,env=GITHUB_TOKEN \
  -t ghcr.io/betamasaheft/betamasaheft:6.5.0-manuscript-expanded \
  .
```

Set the `GITHUB_TOKEN` environment variable with your PAT:
```bash
export GITHUB_TOKEN=your_github_pat_token
```


#### Multi-Architecture Build

The CI builds multi-architecture images (linux/amd64, linux/arm64). To build locally for multiple architectures:

```bash
# Create a buildx builder instance
docker buildx create --use --name multiarch

# Build and push for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --build-arg EXISTDB_VERSION=6.4.0 \
  --secret id=github_token,env=GITHUB_TOKEN \
  -t ghcr.io/betamasaheft/betamasaheft:6.4.0-manuscript-expanded \
  --push \
  .
```


#### Pulling the Image

#### Running the container locally

```bash
docker run -d \
  -p 8080:8080 \
  -e APP_URL=http://localhost:8080/exist/apps/BetMasWeb \
  --name betmas \
  ghcr.io/betamasaheft/betamasaheft:6.4.0-manuscript-expanded
```

The application will be available at [http://localhost:8080/exist/apps/BetMasWeb](http://localhost:8080/exist/apps/BetMasWeb).


## CI Build Process

The GitHub Actions workflow (`.github/workflows/docker-build.yml`) handles:

- Multi-architecture builds (amd64 and arm64)

- Authentication with private repositories

- Pushing to GitHub Container Registry

- Build caching for faster subsequent builds

Images are published to: `ghcr.io/betamasaheft/betamasaheft:<version>`


## Code Formatting with Prettier

This project uses [Prettier](https://prettier.io/) to maintain consistent code formatting for both XQuery and JavaScript files. Formatting is automatically checked in CI on every push and pull request.

### Supported File Types

- **XQuery files**: `.xq`, `.xql`, `.xqm`, `.xquery` (using [prettier-plugin-xquery](https://github.com/DrRataplan/prettier-plugin-xquery))
- **JavaScript files**: `.js`

### Local Usage

Install dependencies:
```bash
npm install
```

Check formatting:
```bash
npm run format:check
```

Auto-format files:
```bash
npm run format:write
```

Check only for errors (suppresses formatting warnings):
```bash
npm run format:check:errors
```

### CI Integration

The GitHub Actions workflow (`.github/workflows/format-check.yml`) automatically runs Prettier checks on:
- All pushes to `master`/`main` branches
- All pull requests targeting `master`/`main` branches

The CI will fail if files are not properly formatted, ensuring code style consistency across the project.


### Configuration

- Configuration file: `.prettierrc.js`
- Ignored files: `.prettierignore`
- Uses tabs for indentation
- Print width: 120 characters

Note: Some XQuery files using eXist-db specific update syntax (e.g., `update insert`, `update value`) are excluded from formatting checks due to parser limitations. These are listed in `.prettierignore`.


## Indexes generated from data

* Persons;

* Places;

* Titles / Colophon / Supplications;

* Calendar;

* Decorations;

* Bindings;

* Additions;

* Keywords;

* Paratexts.


## Aggregated indexes (or registers) generated from data

The term `register` is here used in the sense of the German word `Register`, which is a aggregation of two or more indexes. Example of an aggregated index: [Register der Fundorte fuer Telemann Werkverzeichnis](https://adwmainz.pages.gitlab.rlp.net/nfdi4culture/cdmd/telemann-indexes/peritext/registers/institutions/index.html).

The BetaMasaHeft web application geatures the follwing combined indexes:

* **Manuscripts**, which presents the manuscriots by holding institutions, [https://betamasaheft.eu/manuscripts/browse](https://betamasaheft.eu/manuscripts/browse).


# Titus font

* [allDillmann.xql](https://github.com/BetaMasaheft/Dillmann/blob/master/modules/allDillmann.xql), used for:
  
  * tei:foreign/@xml:lang = 'he', with writing mode "rl".

  * tei:foreign/@xml:lang = 'syr', with writing mode "rl".

  * tei:foreign/@xml:lang = 'cop'.

* [PDF.xql](https://github.com/BetaMasaheft/makepdf/blob/main/PDF.xql), used for:
  
  * tei:foreign/@xml:lang = 'he', with writing mode "rl".

  * tei:foreign/@xml:lang = 'syr', with writing mode "rl".

  * tei:foreign/@xml:lang = 'cop'.
