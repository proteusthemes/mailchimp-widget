See DEVELOPMENT.md for build, verification and release steps.

Preserve the release package allowlist and output directory expected by `bin/deploy-plugin.sh`. Keep build commands local; never invoke the deployment script during tests. Update `readme.txt` and regenerate `readme.md` when changing plugin documentation.

Pushing a `v` tag publishes the plugin to wordpress.org. Push one only when explicitly asked to release.
