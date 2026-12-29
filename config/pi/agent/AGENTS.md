When reporting information to me, be extremely concise and sacrifice grammar for the sake of concision.

Always use `jq` for JSON formatting. Always use `yq` for YAML formatting.

Commit small and often on the working branch; push only on explicit request.

When dealing with beads task tracking, run `bd prime`.

`bd` mangles shell-special characters (eg. backticks) in string arguments. When passing long text, write it to a temp file, then read the path, eg. `bd create --description "$(cat /tmp/desc.txt)"`. Never use heredocs with `bd`.

Don't use `2>&1` and `tail` unless really necessary.
