# coding:utf-8

import requests
from lxml import etree
import codecs
import time
import os


data_path = os.path.abspath(os.path.join(os.path.abspath(__file__), '../'))
if not os.path.exists(data_path+'/data'):
    os.mkdir(data_path+'/data')


def get_header():
    headers = {
        'User-Agent': 'ozilla/5.0 (Macintosh; Intel Mac OS X 10_12_6) AppleWebKit/537.36 (KHTML, like Gecko) '
                      'Chrome/61.0.3163.100 Safari/537.36'}
    return headers


def get_page(url):
    """
    return：标题，点击量，更新时间
    """
    r = requests.get(url, headers=get_header())
    tree = etree.HTML(r.content)
    title = tree.xpath('//div[@class="box-series"]/ul[@class="panel"]/li/div[1]/ul[@class="info-list"]/li[1]/a/text()')
    hits = tree.xpath('//div[@class="box-series"]/ul[@class="panel"]/li/div[1]/ul[@class="info-list"]/li[last()]/text()')
    update_time = tree.xpath('//div[@class="box-series"]/ul[@class="panel"]/li/div[1]/ul[@class="p-info pos-bottom"]/'
                             'li/span/span/text()')
    return title, hits, update_time


def get_page_other(url):
    r = requests.get(url, headers=get_header())
    tree = etree.HTML(r.content)
    title = tree.xpath('//div[@class="box-video"]/div[@class="yk-row"]/div/div/ul[@class="info-list"]/li[1]/a/text()')
    hits = tree.xpath('//div[@class="box-video"]/div[@class="yk-row"]/div/div/ul[@class="info-list"]/li[last()]/text()')
    update = [""]*len(title)
    return title, hits, update


def yield_page(category, other, key):
    if key in other:
        url_week = 'http://list.youku.com/category/show/c_%s_s_1_d_2_p_%d.html?spm=a2h1n.8251845.0.0'
        url_day = 'http://list.youku.com/category/show/c_%s_s_1_d_1_p_%d.html?spm=a2h1n.8251845.0.0'
    else:
        url_week = 'http://list.youku.com/category/video/c_%s_d_2_s_1_p_%d.html?spm=aa2h1n.8251846.0.0'
        url_day = 'http://list.youku.com/category/video/c_%s_d_1_s_1_p_%d.html?spm=aa2h1n.8251846.0.0'
    return url_week, url_day


def main():
    category = {
        u'剧集': '97', u'综艺': '85', u'电影': '96', u'动漫': '100', u'少儿': '177',
        u'音乐': '95', u'教育': '87', u'纪实': '84', u'体育': '98', u'娱乐': '86',
        u'资讯': '91', u'游戏': '99', u'搞笑': '94', u'生活': '103', u'汽车': '104',
        u'科技': '105', u'时尚': '89', u'亲子': '90', u'旅游': '88', u'微电影': '171',
        u'网剧': '172', u'拍客': '174', u'创意视频': '175', u'自拍': '176', u'广告': '102',
        u'VR': 'vr'
    }
    other = {u'剧集', u'综艺', u'电影', u'动漫', u'少儿', u'教育', u'纪实', u'体育', u'VR'}
    get_date = time.strftime('%Y%m%d', time.localtime(time.time()))
    for key in category.keys():
        url_week, url_day = yield_page(category, other, key)
        with codecs.open(data_path+'/data/%s_per_week_%s.csv' % (key, get_date), 'w', encoding='utf-8') as f:
            f.write(u'#%s类本周观看量记录\n' % key)
            for i in range(30):
                if key in other:
                    title, hits, update_time = get_page(url_week % (category[key], i + 1))
                    print(key, title)
                else:
                    title, hits, update_time = get_page_other(url_week % (category[key], i + 1))
                    print(key, title)
                f.write('\n'.join([';'.join(item) for item in zip(title, hits, update_time)]) + '\n')
        with codecs.open(data_path+'/data/%s_per_day_%s.csv' % (key, get_date), 'w', encoding='utf-8') as f:
            f.write(u'#%s类当日观看记录\n' % key)
            for i in range(30):
                if key in other:
                    title, hits, update_time = get_page(url_day % (category[key], i + 1))
                else:
                    title, hits, update_time = get_page_other(url_day % (category[key], i + 1))
                f.write('\n'.join([';'.join(item) for item in zip(title, hits, update_time)]) + '\n')


if __name__ == '__main__':
    main()