Built-in StackStorm Packs

* [ ] Add tests (and possibly find and fix a few bugs) in [the `linux` pack](../../tree/master/contrib/linux)

Exchange Packs

* [ ] [Add a traceroute action to stackstorm-networking_utils](https://github.com/StackStorm-Exchange/stackstorm-networking_utils/issues/15)
* [ ] [Add a traceroute alias to stackstorm-networking_utils](https://github.com/StackStorm-Exchange/stackstorm-networking_utils/issues/15)

StackStorm CI/CD Packs

* [ ] Remove enterprise tasks from st2ci and st2cd workflows (`st2_upgrade_to_enterprise`, etc.) from [st2ci pack](https://github.com/StackStorm/st2ci)
* [ ] Move `git_clone`, `create_vm_role`, `create_vm_windows`, `st2_get_installed_version`, `st2_e2e_tests`, `destroy_vm` out of [st2cd pack](https://github.com/StackStorm/st2cd) and into [st2ci pack](https://github.com/StackStorm/st2ci)
* [ ] Convert the git-related tasks to use the [stackstorm-git pack](https://github.com/StackStorm-Exchange/stackstorm-git) in the [st2ci](https://github.com/StackStorm/st2ci) and [st2cd](https://github.com/StackStorm/st2cd) packs