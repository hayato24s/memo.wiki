# Links
## AWS
- [Amazon VPCとは何か？使い方や構成例を詳しく解説](https://www.sbbit.jp/article/cont1/51188)

## Python
- [How to Optimize Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-optimize-data-transfers-cuda-cc/)
- [PyTorchでの学習・推論を高速化するコツ集](https://qiita.com/sugulu_Ogawa_ISID/items/62f5f7adee083d96a587)

## Go
- [Goでの並行処理を徹底解剖！](https://zenn.dev/hsaki/books/golang-concurrency/viewer/intro)
- [よくわかるcontextの使い方](https://zenn.dev/hsaki/books/golang-context/viewer/intro)

## DB
- [MySQLでプライマリキーをUUIDにする前に知っておいて欲しいこと](https://techblog.raccoon.ne.jp/archives/1627262796.html)

## Nuxt
- [Nuxt 3を使いこなすために基礎から徹底解説](https://reffect.co.jp/vue/nuxt3/)
- [Adding ESLint and Prettier to Nuxt 3 ✨ (2023)](https://dev.to/tao/adding-eslint-and-prettier-to-nuxt-3-2023-5bg)

## Others
- [CLOUD NAVI](https://pfs.nifcloud.com/navi/)
- [kenpapa](https://note.com/kenpapa)

# Tips
## Docker Error
```
sudo rm -rf /var/run/docker
sudo rm /var/run/docker.*
sudo rm -rf ~/Library/Containers/com.docker.docker
```
### Ref.
- https://github.com/docker/for-mac/issues/6499#issuecomment-1263773762
- https://stackoverflow.com/questions/41508511/docker-commands-hanging-with-no-response

## Kill process
```.sh
# Check processes
ps -f -A -o pid,user,lstart,command

# Kill specified process
kill -9 process-id
```
