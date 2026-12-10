# Configuration Instructions

How to set up the shared test catalogue so lab orders and results flow between IsantePLUS and OpenELIS.

You edit two sets of plain CSV files, then restart the system that reads them:

- **IsantePLUS:** [`configs/isanteplus/concepts_update/concepts.csv`](./configs/isanteplus/concepts_update/concepts.csv)
- **OpenELIS:** [`configs/openelis/configuration/backend/`](./configs/openelis/configuration/backend/)

---

## 1. Why this matters

**The LOINC code is the only thing connecting the two systems.**

1. IsantePLUS sends the order with the test's LOINC code.
2. OpenELIS looks for a test with that same code. No match, no order.
3. OpenELIS sends the result back with the test's code, and for tests with a list of answers, the answer's code.
4. IsantePLUS uses those codes to save the result.

The code must be **exactly the same** on both sides, for the test **and** for every answer option. Even a trailing space breaks it.

## 2. How the two systems name things

In IsantePLUS everything is a concept. In OpenELIS a test and an answer are different things.

| IsantePLUS | OpenELIS | OpenELIS file |
| :--- | :--- | :--- |
| Test concept | **Test** | `tests` |
| Answer option concept | **Dictionary entry** | `dictionaries` |
| Link between test and answers | Test result options | `test-results` |

Both sides need a LOINC code, and they must match.

---

## 3. IsantePLUS: the concepts file

### What it does

It **only adds LOINC codes to concepts that already exist**. It does not create concepts, rename them, change their type, or create answer options. All of that must already be in IsantePLUS.

### The columns

```
UUID,NAME,DATA_TYPE,LOINC,NEW_LOINC
21AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA,Haemoglobin,Numeric,718-7,true
```

| Column | Used? | What to put |
| :--- | :--- | :--- |
| `UUID` | **Yes** | The concept UUID from IsantePLUS. The concept is found by this alone. |
| `NAME` | No | For reading only. Ignored by the system. |
| `DATA_TYPE` | No | For reference only. |
| `LOINC` | **Yes** | The code to add. Must match OpenELIS exactly. |
| `NEW_LOINC` | **Yes** | `true` applies the row. Anything else ignores it. |

### Rules

- **Set `NEW_LOINC` to `true`** for any row you want applied. Rows set to `false` are a record of codes already in IsantePLUS — leave them alone.
- **The concept must already exist.** If the UUID is not found, the row is skipped and a warning goes to the log.
- **A wrong code is not replaced.** The new code is added beside the old one. Remove the wrong one from the OpenMRS admin screens.
- **Never put a comma inside `NAME`.** Columns are separated by commas, so a comma in a name shifts everything after it and the row is ignored with no error.
- IsantePLUS must already have the `LOINC` concept source and the `SAME-AS` mapping type, or nothing in the file is applied.

### Installing the file

IsantePLUS reads `/openmrs/concepts_update` on startup. Every `.csv` in that folder is read.

**Normal setup — Tomcat on the server:**

```bash
sudo mkdir -p /openmrs/concepts_update
sudo cp configs/isanteplus/concepts_update/concepts.csv /openmrs/concepts_update/

# Tomcat must be able to read it — adjust the user to match your install
sudo chown -R tomcat:tomcat /openmrs/concepts_update

sudo systemctl restart tomcat
```

`/openmrs/concepts_update` is a full path, not a folder inside Tomcat or OpenMRS. If it is missing, IsantePLUS skips the step quietly — always check the log.

**Only if IsantePLUS runs in Docker**, mount the folder instead. The line is in [`docker-compose.yml`](./docker-compose.yml) under the `isanteplus` service, commented out. Those containers are for local testing only.

Re-running is safe. Nothing already correct is changed.

---

## 4. OpenELIS: the configuration files

All in [`configs/openelis/configuration/backend/`](./configs/openelis/configuration/backend/), one folder per file, read when OpenELIS starts.

Three things to know:

- **Rows are added or updated, never deleted.** Removing a row from a file does not remove it from OpenELIS — use the OpenELIS screens for that.
- **A file is only re-read if you change it.** To force a re-read of an unchanged file, delete its line from the matching `...-checksums.properties` file in the same folder, then restart.
- Blank lines and lines starting with `#` are ignored.

### Reading order

Later files depend on earlier ones:

**1.** `test-sections` → **2.** `sample-types` → **3.** `tests` → **4.** `dictionaries` → **5.** `test-results`

A department or specimen must exist before a test uses it. An answer must exist before a test offers it.

### 4.1 `tests`

```
testName,testSection,sampleType,loinc,isActive,isOrderable,sortOrder,unitOfMeasure,localization:en,localization:fr
Hemoglobin,Hematology,Whole Blood,718-7,Y,Y,1,g/dl,Hemoglobin,Hémoglobine
```

| Column | Required | What to put |
| :--- | :--- | :--- |
| `testName` | **Yes** | To change an existing test this must match its OpenELIS name **exactly**, or you create a duplicate. |
| `testSection` | **Yes** | The department. Must already exist or the row is ignored. |
| `sampleType` | Recommended | The specimen. Must already exist. Separate several with `\|`. |
| `loinc` | **Yes** | Must match the IsantePLUS concept exactly. |
| `isActive` | No | `Y` or `N`. Blank means `Y`. |
| `isOrderable` | No | Must be `Y` for IsantePLUS to order it. Blank means `Y`. |
| `sortOrder` | No | A number, for display order. |
| `unitOfMeasure` | No | Must already exist in OpenELIS or it is ignored. |
| `localization:en/fr` | No | Name shown on screen. |

**The specimen becomes part of the test name.** `Hemoglobin` + `Whole Blood` is stored as `Hemoglobin(Whole Blood)`. Using `Plasma|Serum` creates **two** tests. In `test-results` you still write the plain name, `Hemoglobin`.

### 4.2 `test-sections` — departments

```
testSectionName,description,isActive,sortOrder,isExternal,domain,localization:en,localization:fr
Serology,Serology Department,Y,5,N,CLINICAL,Serology,Sérologie
```

`testSectionName` is required. `domain` is `CLINICAL`, `ENVIRONMENTAL` or `VECTOR`; blank means `CLINICAL`.

**Only add a row if the department is not already in OpenELIS.** The shipped file has no rows because the departments in use already exist.

### 4.3 `sample-types` — specimens

```
description,localAbbreviation,domain,isActive,sortOrder,loinc,localization:en,localization:fr
Cerebrospinal fluid,CSF,H,Y,9,,Cerebrospinal fluid,Liquide céphalo-rachidien
```

`description` and `localAbbreviation` are required. `domain` `H` means human; blank means `H`.

**Only add a row if the specimen is not already in OpenELIS.** The shipped file is empty because Serum, Whole Blood, Plasma, Urines, Variable, Fluid, Sputum and Tissue antemortem all already exist.

### 4.4 `dictionaries` — the answers

Every answer a test can give must be listed here. This is the OpenELIS version of an IsantePLUS answer option.

```
category,dictEntry,localAbbreviation,isActive,sortOrder,loincCode,localization:en,localization:fr
HL,Negatif,ISANTE-001-Neg,Y,1,0000-016,Negative,Negative
```

| Column | Required | What to put |
| :--- | :--- | :--- |
| `category` | **Yes** | A grouping name. Created automatically if new. |
| `dictEntry` | **Yes** | The answer. `test-results` must spell it exactly this way. |
| `localAbbreviation` | No | A short code, not used by another entry. |
| `isActive` | No | `Y` or `N`. Blank means `Y`. |
| `sortOrder` | No | A number, for display order. |
| `loincCode` | **Yes** | Must match the answer option concept in IsantePLUS. |
| `localization:en/fr` | No | Wording shown on screen. |

The same word can exist in more than one category, so note which you used.

**Only add a row if the answer is not already in OpenELIS.**

### 4.5 `test-results` — result type and answer list

```
testName,resultType,resultValue,dictionaryCategory,sortOrder,isQuantifiable,isActive,isNormal,significantDigits,flags
Hemoglobin,N,,,1,Y,Y,Y,2,
Urine pregnancy test,D,Negatif,HL,2,N,Y,Y,,
Urine pregnancy test,D,Positif,HL,3,N,Y,N,,
```

| Column | Required | What to put |
| :--- | :--- | :--- |
| `testName` | **Yes** | Plain test name, **without** the `(Specimen)` part. When several tests share the name, only the first is changed: write the full name with its specimen, e.g. `HIV VIRAL LOAD(Plasma)`, to reach one of them. |
| `resultType` | **Yes** | See below. |
| `resultValue` | For `D` | The answer, spelled exactly as in `dictionaries`. |
| `dictionaryCategory` | For `D` | That answer's category. |
| `sortOrder` | No | A number, for display order. |
| `isQuantifiable` | No | `Y` for a measured number, `N` for a list. Blank means `N`. |
| `isActive` | No | `Y` or `N`. Blank means `Y`. |
| `isNormal` | No | `Y` marks the normal or expected answer. |
| `significantDigits` | Numbers only | Decimal places, e.g. `2`, or `0` for whole numbers. Blank keeps what the test already has. Use `0` when the IsantePLUS concept takes whole numbers: IsantePLUS drops a result with decimals for such a concept. |
| `flags` | No | `H` for high, `L` for low. |

**Result types**

| Code | Means | Rows to write |
| :--- | :--- | :--- |
| `N` | A number | One row. Leave `resultValue` and `dictionaryCategory` empty. |
| `D` | A list of answers | One row per answer. |
| `R` | Free typed text | One row. |
| `A` | Letters and numbers | One row. |
| `T` | A titre, e.g. `1:10` | One row per value. |
| `M` | Several answers at once | One row per answer. |
| `C` | Answers depending on an earlier choice | One row per answer. |

**If an answer is not in `dictionaries`, that row is ignored.** This is the most common mistake: the test loads but has nothing to choose from.

**Offer only the answers the Lab form can show.** An answer comes back to IsantePLUS as the concept that carries its `loincCode`. If the test's field on the Lab form does not list that concept, the result reaches Lab History but the field stays empty. An answer with no `loincCode` does not come back at all. Keep such answers with `isActive` = `N` until the Lab form lists them. A row with `N` also switches off an answer that is already in the database.

---

## 5. Do I add it, or is it already there?

**If it exists, just refer to it. If not, add it first.**

| You need | Already exists | Does not exist |
| :--- | :--- | :--- |
| A department | Name it in `tests` → `testSection` | Add to `test-sections` **first** |
| A specimen | Name it in `tests` → `sampleType` | Add to `sample-types` **first** |
| An answer | Name it in `test-results` → `resultValue` | Add to `dictionaries` **first** |
| A test | Use its **exact** name in `tests` | Add to `tests` |

Check in OpenELIS under **Administration → Test Management**. Adding something already there is not dangerous, but it can quietly change a name or code other tests rely on.

---

## 6. Adding a new test

### A test that gives a number — Creatinine, `2160-0`

**1.** Concepts file:

```
8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA,Creatinine,Numeric,2160-0,true
```

**2.** `tests` — same code:

```
Creatinine,Biochemistry,Serum,2160-0,Y,Y,50,mg/dl,Creatinine,Créatinine
```

**3.** `test-results` — one row:

```
Creatinine,N,,,50,Y,Y,Y,2,
```

**4.** Restart both systems.

Nothing goes in `dictionaries` for a numeric test.

### A test with a list of answers — Malaria RDT, Positive or Negative

**1.** Concepts file — the test and each answer are separate concepts:

```
32AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA,Malaria RDT,Coded,70563-8,true
703AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA,POSITIVE,N/A,0000-017,true
664AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA,Negative,N/A,0000-016,true
```

**2.** `dictionaries` — the answers, with the answer codes:

```
Test Result,Malaria Positive,ISANTE-200-MP,Y,200,0000-017,Positive,Positif
Test Result,Malaria Negative,ISANTE-201-MN,Y,201,0000-016,Negative,Négatif
```

**3.** `tests` — the test code:

```
Malaria RDT,Hematology,Whole Blood,70563-8,Y,Y,60,,Malaria RDT,TDR Paludisme
```

**4.** `test-results` — one row per answer:

```
Malaria RDT,D,Malaria Positive,Test Result,60,N,Y,N,,
Malaria RDT,D,Malaria Negative,Test Result,61,N,Y,Y,,
```

**5.** Restart both systems.

Codes that must match: `70563-8` for the test, `0000-017` and `0000-016` for the answers.

---

## 7. Checking it worked

### In OpenELIS

**Administration → Test Management.** Confirm the test is there with the right department and specimen, the LOINC code matches the concepts file, all answers appear, and the test is active and orderable.

### In IsantePLUS

Open the OpenMRS **Dictionary**, search the concept, check its mappings show `LOINC` with your code. If two different codes appear, remove the wrong one.

### In the logs

**IsantePLUS** shows a line like:

```
Processed concepts.csv: added=12, skipped=300, notFound=3, errors=0
```

`notFound` above zero means some UUIDs are not in this database.

**OpenELIS** logs to `configs/openelis/logs/oeLogs/openELIS.log`:

| Message | Fix |
| :--- | :--- |
| `Test section '...' not found` | Add it to `test-sections` |
| `Sample type '...' not found` | Add it to `sample-types` |
| `Dictionary entry '...' not found` | Add it to `dictionaries` |
| `... data rows were SKIPPED` | Reason is just above |

### Try a real order

1. IsantePLUS patient dashboard → Laboratory form → choose `OpenELIS` → select the test → send. Tick every test before the first save: editing a saved Lab form sends nothing.
2. It should appear in OpenELIS under **Electronic Orders**. If not, the test's LOINC codes do not match.
3. Enter and validate the result in OpenELIS.
4. In IsantePLUS, run the OpenELIS Pull Task. The result should appear. If a list-of-answers test does not come back, the **answer's** code does not match.

Every message between the two systems is recorded in OpenHIM.

---

## 8. Tests with no matching entry in the concepts file

These nine OpenELIS tests have a LOINC code that appears nowhere in the concepts file.

**This is not automatically a fault.** The concepts file only lists concepts whose code had to be added, so a code missing from it usually means IsantePLUS already had the right one. Check each in the OpenMRS **Dictionary** before changing anything.

| LOINC | Test | Department | Specimen |
| :--- | :--- | :--- | :--- |
| `6355-2` | Chlamydia trachomatis Ag, immunofluorescence | Hematology | Variable |
| `6361-0` | Clostridium difficile toxin A+B, immunoassay | Hematology | Serum |
| `7853-5` | Cytomegalovirus IgM | Hematology | Serum |
| `13949-3` | Cytomegalovirus IgG | Hematology | Serum |
| `25338-5` | Dengue virus IgM | Hematology | Serum |
| `25836-8` | HIV VIRAL LOAD | Molecular Biology | Plasma |
| `29676-4` | Dengue virus IgG | Hematology | Serum |
| `32188-5` | Cerebrospinal fluid AFB stain | Hematology | Fluid |
| `45009-8` | Chlamydia trachomatis Ab, immunofluorescence | Hematology | Serum |

For each one:

- **The concept has the code already** — nothing to do.
- **The concept has no code, or a different one** — add a row to the concepts file with the concept's UUID, this code, and `true`.
- **No such concept exists** — create it in IsantePLUS first. The concepts file cannot create concepts.

**Look at `HIV VIRAL LOAD` closely.** OpenELIS gives it `25836-8`, which is the quantitative viral load. The concepts file has a concept called `HIV VIRAL LOAD QUALITATIVE` with `48510-2`, which is the qualitative one. These are genuinely two different codes, so this may be correct — but if the two are meant to be the same test, one side is wrong. It is also the only one of the nine with no row in `test-results`, so unless a result type is already set for it in OpenELIS, results cannot be entered against it.

---

## 9. Deployment notes

### Lab modules in IsantePLUS

Install both files from [`configs/isanteplus/custom_modules/`](./configs/isanteplus/custom_modules/) in the `modules` folder of the OpenMRS data directory, remove any older version of the same module, then restart Tomcat.

| Module | What it does |
| :--- | :--- |
| `labintegration-2.3.13-SNAPSHOT.omod` | Creates one test order per ticked test when a Lab form with destination `OpenELIS` is saved for the first time. Editing a saved form creates no order. |
| `labonfhir-1.5.1-SNAPSHOT.omod` | Sends the Lab form's orders to OpenELIS as one request, and files each returned result in the field where the Lab form shows it. |

### OpenELIS must start once

The OpenELIS `3.2.1.10` image starts the application twice in the same Tomcat, so two copies poll for orders and each order can arrive twice in **Electronic Orders**. [`configs/openelis/tomcat/oe_server.xml`](./configs/openelis/tomcat/oe_server.xml) is that image's `server.xml` with `autoDeploy="false" deployOnStartup="false"`, and `docker-compose.yml` mounts it.

The file belongs to `3.2.1.10` only. When you move to another OpenELIS image, remove the mount: newer images already start once, and an old `server.xml` must not be used with a different version.

### The OpenELIS Pull Task

IsantePLUS fetches results every 30 seconds with the scheduler task **OpenELIS Pull Task**. After every IsantePLUS restart, open **Administration → Manage Scheduler** and check that it is started. If it is not, start it: until then no result comes back.

### Decimals

`significantDigits` in `test-results` sets how many decimals OpenELIS keeps. Numeric tests whose IsantePLUS concept accepts decimals use `2`, and urine specific gravity uses `3`. A test whose concept takes whole numbers only uses `0`: IsantePLUS drops a result with decimals for such a concept, with no error, and the order stays open.

Two concepts take whole numbers although their results need decimals: Glycemie (887), which OpenELIS reports in g/l (normal 0.7 to 1.1), and Basophiles (1341, normal 0 to 0.5 %). Their OpenELIS tests keep decimals, so those results do not reach IsantePLUS until the two concepts accept decimals.

---

## 10. Tests that need a change in IsantePLUS

Eight Lab form fields still do not complete the round trip with this configuration. The cause is in IsantePLUS, which is the source of truth, so the fix is made there.

| Lab form field | What goes wrong | Fixed in |
| :--- | :--- | :--- |
| Levures simples and Levures bourgeonnantes, female and male branches of Goutte pendante (4 fields) | Both concepts carry LOINC `32765-0`, so OpenELIS cannot tell the orders apart and receives them with no test. | Concept dictionary, plus the OpenELIS `tests` file |
| Glycemie (`887`) and Basophiles (`1341`) | The concepts take whole numbers only, so IsantePLUS drops every result with decimals and the order stays open. | Concept dictionary |
| Determine VIH, CDV panel | The CDV field lists only Positif and Négatif. A POOR SAMPLE QUALITY result shows as the number `1304`. | Lab form |
| Syphilis test rapide, CDV panel | The Lab form has two checkboxes for concept `163626`. A CDV order shows its tick and result in the serology field, and the CDV field stays empty. | Lab form |

The steps use the OpenMRS administration page, `/openmrs/admin/index.htm` on your IsantePLUS address, opened as an administrator. A concept opens for editing at `/openmrs/dictionary/concept.form?conceptId=<id>`.

**Concept changes stay. Lab form changes do not.** On every start, the isanteplus module writes its own copy of the Lab form back. A change made in **Manage HTML Forms** fixes the form until the next restart. To keep it, make the same change in `omod/src/main/webapp/resources/htmlforms/Lab.xml` of the [isanteplus module](https://github.com/IsantePlus/openmrs-module-isanteplus) and deploy the new build.

After each fix, order the test on a new Lab form and follow it through as in [Try a real order](#try-a-real-order).

### Levures: give each concept its own code

1. Open concept `163646` for editing. Under **Mappings**, click **Create New Term**: source `LOINC`, code `0000-306`, name `Simple yeast in microscopy of saline mount`. Then click **Add Mapping**, choose relationship `SAME-AS` and the new term, and click **Save Concept**.
2. Do the same for concept `163647` with code `0000-307`, name `Budding yeast in microscopy of saline mount`.
3. In OpenELIS [`tests`](./configs/openelis/configuration/backend/tests/example-tests.csv), set `loinc` to `0000-306` for `Simple yeast in microscopy of saline mount` and to `0000-307` for `Budding yeast in microscopy of saline mount`, then restart OpenELIS. The loader updates the code of an existing test.

The `32765-0` mapping can stay: when a concept has a `SAME-AS` code, that is the code IsantePLUS sends. Instead of steps 1 and 2, you can change the two yeast rows of the concepts file to the new codes with `NEW_LOINC` = `true` and restart IsantePLUS.

### Glycemie and Basophiles: accept decimals

1. Open concept `887` for editing, tick **Allow Decimal?** and click **Save Concept**.
2. Do the same for concept `1341`.

Nothing changes in OpenELIS: both tests already keep decimals.

### Determine VIH, CDV panel: add the missing answer

1. **HTML Form Entry → Manage HTML Forms** (French: **Gestion des formulaires HTML**), open **Analyse de Laboratoire**.
2. Find the CDV result field, `id="firsttestvih"`, and give it the same answers as the serology field:

   ```xml
   answerConceptIds="CIEL:703,CIEL:664,CIEL:1304" answerLabels="Positif,Négatif,ECHANTILLON DE PAUVRE QUALITÉ"
   ```

3. Click **Save Changes**, and make the same change in `Lab.xml`.

### Syphilis test rapide, CDV panel: one checkbox for the test

The serology checkbox (`id="idsyphitestrap21"`) and the CDV checkbox (`id="cdvsyphilis"`) save the same value, so the form cannot tell them apart. In **Manage HTML Forms**, remove the CDV checkbox and the result field after it, and tick the serology **Syphilis Test Rapide** for a CDV visit. Click **Save Changes**, and make the same change in `Lab.xml`.

The CDV Determine VIH checkbox shows another way: it is wrapped in its own `obsgroup` (`groupingConceptId="c09e78cd-9447-4013-95a7-a8b3f4300b87"`), which keeps it apart from the serology Determine checkbox. Wrapping the CDV syphilis checkbox the same way may also work, but it has not been tested.
