# WordBM tahmin listesi

WordBM Android oyununun tahmin olarak kabul ettiği 5 harfli Türkçe kelimeler: [tahmin-listesi.txt](tahmin-listesi.txt). Her satırda bir kelime vardır; UTF-8 ve büyük harflidir.

## Lisans

Liste [hunspell-tr](https://github.com/tdd-ai/hunspell-tr) sözlüğünden türetilmiştir (commit `7302eca5f3652fe7ae3d3ec06c44697c97342b4e`) ve onun gibi [Mozilla Public License 2.0](LICENSE) ile sunulur.

> This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0. If a copy of the MPL was not distributed with this file, You can obtain one at https://mozilla.org/MPL/2.0/.

## Yapılan değişiklikler

- Yalnızca 5 harfli kök kelimeler alındı, çekimli biçimler çıkarıldı.
- Derlemlerde hiç geçmeyen kelimeler çıkarıldı.
- Şapkalı harfler düz harfe, bütün harfler büyük harfe çevrildi.

## Atıf

- Ali Safaya, Emirhan Kurtuluş, Arda Göktoğan, Deniz Yuret. "Mukayese: Turkish NLP Strikes Back." Findings of the Association for Computational Linguistics: ACL 2022. https://aclanthology.org/2022.findings-acl.69
- Kelimelerin kullanımda olup olmadığı Leipzig Corpora Collection (`tur_mixed_2014_1M`) sıklıklarıyla denetlendi. D. Goldhahn, T. Eckart, U. Quasthoff. "Building Large Monolingual Dictionaries at the Leipzig Corpora Collection: From 100 to 200 Languages." LREC 2012. https://wortschatz.uni-leipzig.de/en/download
