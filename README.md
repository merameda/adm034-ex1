# ADM-034 Exercise 1 - Jobs, Steps, Artifacts

The final workflow is in .github/workflows/assembly.yml. It represents the intended end state after Step 7. Step 9's deliberate exit 1 is undone, as the exercise instructs.

## Final run

The workflow has 11 jobs: start, three build jobs, three vehicle test jobs, test_all, and three deploy jobs. The three builds wait for start and can then run in parallel. Each deploy job waits for its own vehicle test. test_all checks that all vehicle files exist and that no invoice was uploaded.

The three vehicle artifacts contain only their vehicle file and spare-parts file. The invoices remain in the build job workspace and are excluded from the artifacts. Failure artifacts are uploaded only when a deploy job fails.

## Exercise questions

1. **Why can test_car not see the file build_car made?** Each GitHub Actions job runs on a separate runner with a separate filesystem. A file created in one job is not automatically available in another job; it must be transferred as an artifact.
2. **What makes a job wait?** A job-level needs dependency. For example, needs: build_car makes test_car wait for build_car to finish successfully.
3. **needs: x versus needs: [a, b, c]?** The first waits for one named job. The list waits for every named job to finish successfully before this job starts.
4. **When does a step with if: failure() run?** It runs when an earlier step in the same job has failed. Here, that lets a deploy job upload its vehicle file as diagnostic evidence after a deployment failure.
