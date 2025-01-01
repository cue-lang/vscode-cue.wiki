Some WIP notes on the checklist to perform when cutting a new release with version `$version` (e.g. `v0.0.8`) of `vscode-cue`:

* Ensure `extension.npm.version` in https://github.com/cue-lang/vscode-cue/blob/master/extension/extension.cue is updated to correspond to `$version`, the version you plan to release, in a commit `$commit` and that the trybots pass against this commit. 
* [Create a new tag](https://review.gerrithub.io/admin/repos/cue-lang/vscode-cue,tags) with `$version` against `$commit` as `chiefcueckoo`
* Verify that the trybot [workflows run successfully](https://github.com/cue-lang/vscode-cue/actions) against `$version`