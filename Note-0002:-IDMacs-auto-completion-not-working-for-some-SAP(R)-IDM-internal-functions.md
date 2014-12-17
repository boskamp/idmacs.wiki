## Symptom
IDMacs does not provide auto-completion for some SAP(R) IDM internal JavaScript functions, such as Instr, Mid and Left.
## Additional Keywords
none
## Reason and Prerequisites
The SAP(R) IDM job "Export SAP IDM Symbols" included in IDMacs generates code templates for SAP(R) IDM's internal functions. However, the list of functions for which a code template is generated may be incomplete. This can have a couple of reasons:

1. The missing function is flagged as "undocumented" in the context of SAP(R) IDM's internal function uHelp(). IDMacs will not generate code templates for such functions by default.
2. There is no description of the missing function in the output of uHelp() at all.

## Solution
Open the job "Export SAP IDM Symbols" in the SAP(R) IDM Designtime set job constant

    IDMACS_UNDOCUMENTED_BUILTINS = true

(Re-)Execute the job to generate all code templates, including undocumented internal functions. Then re-start Emacs and check whether auto-completion for the affected function is working now.

If auto-completion still doesn't work, create the required code template manually as described below.

Create a plain text file in directory 

    %EMACS_DIR%\etc\idmacs\snippets\js2-mode

where %EMACS_DIR% is a placeholder for your Emacs installation directory, such as C:\emacs-24.3. The name of the file you create in this directory must be identical to the name of the function, e.g. Instr, you wish to provide auto-completion for.

Add the appropriate code template for your function as content of this text file. You may need to use the SAP(R) IDM help file or online documentation to find out the exact signature of your function first. The templating system used by IDMacs is [YASnippet](https://github.com/capitaomorte/yasnippet). The exact syntax you need for authoring YASnippet code template is documented [here](http://capitaomorte.github.io/yasnippet/snippet-development.html)
##Example
To create a code template for function Instr with Emacs installed in C:\emacs-24.3, create a text file

    C:\emacs-24.3\etc\idmacs\snippets\js2-mode\Instr

and add the following text content to this file:

    # name: Instr
    # --
    Instr(
        ${1:intStartpos}
        ,${2:InputString}
        ,${3:SearchString}
        ,${4:iFlag}
    )$0

Save the text file. If you already have a running session of Emacs, you may need to execute command

    M-x yas-reload-all

or alternatively restart Emacs before your new template will become available during auto-completion.