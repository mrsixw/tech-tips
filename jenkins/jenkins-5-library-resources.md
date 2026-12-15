# 5 - Jenkins Shared Libraries: fetch companion files from `resources/`

Your library has a little JSON template or text file to go with its Groovy code? Keep it in `resources/`.

With an external Shared Library loaded (for example, with `@Library`), put the file under `resources/` and load it with `libraryResource`:

`resources/org/example/pipeline/settings.json` maps to `org/example/pipeline/settings.json` in the step:

```groovy
def settings = libraryResource 'org/example/pipeline/settings.json'
echo settings
```

The step returns the resource as a string, ready for a parser or another Pipeline step. Jenkins documents `libraryResource` for external Shared Libraries; it is not supported for Jenkins' legacy internal library mechanism.

It’s a tidy way to keep code and its companion data travelling together.

## Sources

- [Jenkins: Extending with Shared Libraries](https://www.jenkins.io/doc/book/pipeline/shared-libraries/) — resource layout and `libraryResource`; checked 15 Dec 2026.
- [Pipeline: Groovy Libraries plugin](https://plugins.jenkins.io/pipeline-groovy-lib/) — public plugin; release 822.vc95f70dea_db_7 requires Jenkins 2.555.1 for that release; checked 15 Dec 2026.
