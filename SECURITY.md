# Security Policy

Please report suspected vulnerabilities privately through GitHub's private
vulnerability reporting: open the repository's **Security** tab and choose
**Report a vulnerability**. Please do not open public issues for security
problems, and do not include real configuration files or secrets in a report.

## Supported versions

Only the latest release receives fixes.

## Scope

The tool (`config-baseline`) reads two files named by the user and writes a report
to standard output. Issues of particular interest:

- a configuration or baseline value appearing in a report or an error message;
- a report without findings for a configuration that breaks a rule of the
  baseline;
- reading any other file than the two named ones, or changing a file;
- a file that makes the tool crash or use memory or time out of proportion to
  its size;
- any way to make the tool execute a command or open a network connection.

The tool does not verify who approved a baseline, encrypt files, or stop other
processes from changing them. See [Security](README.md#security) in the README.
