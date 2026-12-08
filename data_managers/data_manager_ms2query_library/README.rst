MS2Query library data manager
=============================

Installs pre-trained MS2Query libraries into the ``ms2query_libraries`` tool data
table used by the ``ms2query`` tool (repository ``ms2query``).

Libraries
---------

===========================  ==========================================  ==========
 Library                      DOI                                         Size
===========================  ==========================================  ==========
 GNPS 15-12-2021 (positive)   10.5281/zenodo.7947603                      ~2 GB
 GNPS 15-12-2021 (negative)   10.5281/zenodo.7944658                      ~0.9 GB
===========================  ==========================================  ==========

The files are downloaded from Zenodo on request and verified against the MD5
checksums reported by the Zenodo API. Files that already exist with the expected
checksum are reused, so repeating an installation (or a nightly test with a cached
data path) does not download them again.

The download is written to the ``extra_files_path`` of the data manager output
dataset. When the data manager finishes, the Galaxy data manager framework moves
that directory to ``$GALAXY_DATA_MANAGER_DATA_PATH/ms2query_libraries/<value>``
(merging into an existing directory) and stores the final absolute path in the
data table.

The data table ``value`` (and therefore the directory name) is the library DOI
with ``/`` replaced by ``_``, e.g. ``10.5281_zenodo.7947603``. DOIs are unique and
version specific, so installing a newer version of a library adds a separate
entry instead of replacing one that existing workflows may still point to.

The download runs on the Galaxy server and needs internet access plus about
twice the library size in free disk space. If Galaxy runs tools in containers,
check that the ``ms2query_libraries`` directory is mounted into job containers
(part of the standard ``tool_data_path`` handling).

Data table columns
------------------

``value``, ``name``, ``path``, ``polarity``, ``ms2query_version``, ``doi``,
``description``

Tests
-----

On branch ``ms2query-roundtrip`` the test downloads the real negative mode bundle
(~0.9 GB, needs internet access) and registers it in the data table; the matching
test in ``tools/ms2query`` consumes that installation in the same Galaxy. Run
both together so that the data manager test runs first (planemo keeps the order
of the arguments) and both use the same ``ms2query_libraries`` table::

    planemo test --biocontainers --tool_data_table \
        data_managers/data_manager_ms2query_library/tool_data_table_conf.xml.test \
        data_managers/data_manager_ms2query_library/data_manager/ms2query_library_manager.xml \
        tools/ms2query/ms2query.xml

Requirements: network access to Zenodo, about 2 GB free disk space, containers
(or conda) for the ``ms2query``/``ms2deepscore``/``python`` requirements, and a
clean ``test-data/ms2query_libraries.loc`` plus a fresh Galaxy root (the table
disallows duplicate entries, so a library installed by an earlier run makes the
data manager test fail).

The offline variant of the tests (both bundles in ``--run-test`` mode with a
synthetic 30 spectra library) lives on the ``ms2query`` branch::

    planemo test data_manager/ms2query_library_manager.xml

``tool_data_table_conf.xml.test`` (pointing at ``test-data/ms2query_libraries.loc``)
gives the data manager framework a writable location, so a successful data manager
job also exercises the ``<move>``/``<value_translation>`` machinery. Rows written
there are development artefacts and can be deleted.

End-to-end checks
-----------------

Without Galaxy (validates the data contract, needs the download)::

    python data_manager/install_ms2query_library.py --bundle negative \
        --ms2query-version 1.2.3 --target ./extra_files --out dm.json
    # then move ./extra_files to $GALAXY_DATA_MANAGER_DATA_PATH/ms2query_libraries/<value>,
    # write the loc row with that absolute path, and run the ms2query tool with
    # --library/--ionmode/--library-version taken from the loc row

With Galaxy (validates the framework seam) run the data manager tests against a
real Galaxy and keep the temporary instance so the result can be inspected::

    planemo test --galaxy_root /path/to/galaxy --no_dependency_resolution \
        --no_cleanup data_manager/ms2query_library_manager.xml

The tests pass without downloading (``--run-test``); afterwards the seam can be
checked directly:

- ``test-data/ms2query_libraries.loc`` has one row per bundle and run, with the
  translated absolute path, e.g.
  ``<galaxy_root>/tool-data/ms2query_libraries/10.5281_zenodo.7947603``
- that directory exists and contains the eight library files, i.e. Galaxy moved
  the output's ``extra_files_path`` into the data directory (``move_merge``, so a
  repeated installation merges into the existing directory)

Round trip in a single ``planemo test`` run
------------------------------------------

A data manager test that downloads a real bundle and a tool test that consumes
that installation can run against the same Galaxy in one invocation, because
planemo preserves the order of the runnables given on the command line and
Galaxy reloads the data table after a data manager job::

    planemo test --galaxy_root /path/to/galaxy \
        --tool_data_table data_managers/data_manager_ms2query_library/tool_data_table_conf.xml.test \
        data_managers/data_manager_ms2query_library/data_manager/ms2query_library_manager.xml \
        tools/ms2query/ms2query.xml

For that, adapt two tests locally:

- in the data manager tests, drop ``<param name="run_test" value="true"/>`` for the
  negative bundle (downloads ~0.9 GB) and assert the values of the negative
  library;
- in ``tools/ms2query/ms2query.xml`` add a test that selects
  ``10.5281_zenodo.7944658`` and uses a few negative-mode query spectra.

Start from a clean ``test-data/ms2query_libraries.loc`` (the table disallows
duplicate entries, so a stale row fails the run) and, for container-based
instances, keep the regular dependency resolution instead of
``--no_dependency_resolution``. The run takes about five minutes and depends on
Zenodo, which is why this is not part of the committed per-test suite: the
committed tests stay offline and use the synthetic fixture.

The table is declared with ``allow_duplicate_entries="False"``, so a library can be
registered only once: installing it again makes Galaxy refuse the duplicate row and
the data manager job ends in an ``exec_after_process`` error. To re-install, delete
the row from ``tool-data/ms2query_libraries.loc`` and the
``ms2query_libraries/<value>`` directory first (file-level MD5 reuse still helps when
a partially failed installation is repeated). Because of this, the test loc file
must be committed empty: a stale row from an earlier test run would make the next
run fail.

A newer version of a library has a different DOI, hence a different ``value``, and
can be installed next to the old one.
