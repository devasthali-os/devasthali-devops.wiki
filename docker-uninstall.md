```bash
## see https://nektony.com/how-to/uninstall-docker-on-mac
echo "------ removing docker ------------"
rm -rf /Applications/Docker\ 2.app/
rm -rf ~/Library/Application\ Scripts/group.com.docker/
rm -rf ~/Library/Containers/
rm -rf ~/.docker
rm -rf ~/Library/Preferences/com.docker.docker.plist
rm -rf ~/Library/Saved\ Application\ State/com.electron.docker-frontend.savedState
rm -rf /Library/PrivilegedHelperTools/com.docker.vmnetd
rm -rf /Library/LaunchDaemons/com.docker.vmnetd.plist
rm -rf /usr/local/lib/docker
rm -rf ~/Library/Group\ Containers/group.com.docker
rm -rf ~/Library/Preferences/com.electron.docker-frontend.plist
rm -rf ~/Library/Cookies/com.docker.docker.binarycookies
rm -rf ~/Library/Application\ Support/Docker\ Desktop
echo ""
echo "------ docker removed ------------"
```