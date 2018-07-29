### getting started

1. fedpkg clone $(PACKAGE)

2. fedpkg import $(PATH_TO_SRPM)

3. Update spec file

$ vim apt-cacher-ng.spec
$ git add $SPEC_FILE

4. git commit -m “Update to”

5. git push

6. fedpkg build

7. fedpkg update
– (Need to update info)

各バージョンごとにアップデート

8. fedpkg switch-branch F_VERSION
– eg: fedpkg switch-branch f20

9. git merge master

10. git push

11. fedpkg build

12. fedpkg update

8 ~ 12
fedpkg switch-branch F_VERSION && git merge master && git push && fedpkg build && fedpkg update

### troubleshooting

[permission denied](permission_denied)
