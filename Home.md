## https
```
sudo yum install epel-release mod_ssl certbot
sudo yum install python-certbot-apache
```
IP申請可用Certbot
config設定和windows差不多

## openai翻譯
[下載](https://github.com/yetone/openai-translator/releases/tag/v0.0.13%EF%BC%8C%E4%B8%8B%E8%BC%89%E4%B8%A6%E8%A7%A3%E5%A3%93%E7%B8%AE)
使用擴充功能加入，需申請api key

## Line+openai
[參考資料](https://mrmad.com.tw/chatgpt-line-robot-creation-teaching)<br>
[原始專案](https://github.com/memochou1993/gpt-ai-assistant)<br>
到Vercel import專案，同樣需申請api key

## 自動產生字幕
[原始專案](https://github.com/tomchang25/whisper-auto-transcribe)<br>
需pytohn3和git
```
git clone https://github.com/tomchang25/whisper-auto-transcribe.git
cd whisper-auto-transcribe
```
到`http://127.0.0.1:7860`看是否有執行成功

## DNS(Domain Name System)
訪問DNS
```
nslookup lcitp.nqu.idv.tw 168.95.192.1
```
![image](https://github.com/DE45A/linux/assets/79677939/6d874e6b-63df-4f01-bbfc-93f32b599c2d)

常用的DNS ip
```
168.95.192.1 中華電信
8.8.8.8 google
```