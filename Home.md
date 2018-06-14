Welcome to the rileypeterson.github.io wiki!
Some fun webdriver code to run:
```
from selenium import webdriver
from selenium.webdriver.common.keys import Keys
chrome_path = r"C:\Users\Riley Peterson\Downloads\chromedriver.exe"
driver = webdriver.Chrome(chrome_path)
driver.get('https://rileypeterson.github.io/')
x,y,sub = driver.find_element_by_xpath('//*[@id="root"]/div/input[1]'),driver.find_element_by_xpath('//*[@id="root"]/div/input[2]'),driver.find_element_by_tag_name('button')
for xs in range(20, 40):
    x.clear();x.send_keys(xs)
    for ys in range(20, 40):
        y.clear();y.send_keys(ys)
        sub.click()
```
