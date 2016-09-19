Сайт [Poco](https://pocoproject.org)

Качаем *Basic Edition* для Убунты, сейчас это https://pocoproject.org/releases/poco-1.7.5/poco-1.7.5.tar.gz. Разархивируем и заходим в папку
```
gunzip poco-1.7.5.tar.gz
tar -xf poco-1.7.5.tar
cd poco-1.7.5
```

Компилируем и устанавливаем
```
./configure --static --no-tests
make -j$(nproc)
sudo make install
```
