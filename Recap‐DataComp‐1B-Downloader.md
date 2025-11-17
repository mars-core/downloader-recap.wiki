```
Recap-DataComp-1B Downloader - 完整使用文档

MarsCore（火星代码）——由中国开发者Mars（原名MA YU CHAO ）创立开发.
marscore.downloader.recap这这是一个强大的多进程、多线程 Parquet 文件图像下载器，支持断点续传、进度监控和错误恢复。专门用于从包含图像 URL 的 Parquet 文件中批量下载图片,支持多进程+多线程组合，每个进程负责一个parquet文件，每个partquet支持多线程切片分段下载图片，主要支持下载Recap-DataComp-1B多模态数据集


安装：pip install marscore



使用示例：
python
  #默认1线程+10线程
 results = marscore.downloader.recap(
        urls=download_urls
      
    )

#带制定进程 线程参数
results = marscore.downloader.recap(
    urls=download_urls,
    process=1,
    threads=20,
    output_dir='output/parquet_images',
    retry_num=3,
 
)
参数详解
1. urls - 下载源列表
类型: List[str] 或 str
默认值: 无（必需参数）

使用场景和示例：
场景 1: 远程 Parquet 文件下载

python
# 单个远程文件
urls = "https://huggingface.co/datasets/UCSC-VLAA/Recap-DataComp-1B/resolve/main/data/train-00001.parquet"

# 多个远程文件
urls = [
    "https://huggingface.co/dataset1/train-00001.parquet",
    "https://huggingface.co/dataset1/train-00002.parquet",
    "https://huggingface.co/dataset2/validation.parquet"
]
场景 2: 本地 Parquet 文件处理

python
# 单个本地文件
urls = "/path/to/local/data.parquet"

# 多个本地文件
urls = [
    "/data/train-00001.parquet",
    "/data/train-00002.parquet",
    "/data/validation.parquet"
]
场景 3: 混合远程和本地文件

python
urls = [
    "https://remote-server.com/data1.parquet",  # 远程
    "/local/path/data2.parquet",               # 本地
    "https://another-server.com/data3.parquet" # 远程
]
场景 4: 批量文件模式

python
# 使用 glob 模式生成文件列表
import glob
urls = glob.glob("/data/train-*.parquet")

# 或者手动构建序列
urls = [f"https://server.com/train-{i:05d}.parquet" for i in range(1, 101)]
2. process - 进程数量
类型: int
默认值: 10

使用场景和示例：
场景 1: 单文件处理

python
# 单个文件使用 1 个进程
process=1  # 专注于单个文件的下载

# 单个大文件使用多进程解析
process=2  # 虽然单个文件，但可以用多进程处理内部图像下载
场景 2: 多文件并行处理

python
# 10个文件，10个进程（每个文件一个进程）
urls = [f"file{i}.parquet" for i in range(10)]
process=10  # 最大并行度

# 20个文件，但限制为5个进程（每个进程处理4个文件）
urls = [f"file{i}.parquet" for i in range(20)]
process=5   # 资源受限环境

# 100个文件，使用10个进程（每个进程处理10个文件）
urls = [f"file{i}.parquet" for i in range(100)]
process=10  # 批量处理模式
场景 3: 资源优化配置

python
# 低资源环境（CPU核心少）
process=2   # 只使用2个核心

# 高资源环境（服务器）
process=16  # 使用16个核心并行处理

# 自适应配置（根据文件数量）
urls = get_download_urls()  # 获取URL列表
process = min(len(urls), os.cpu_count())  # 不超过CPU核心数
3. threads - 线程数量
类型: int
默认值: 20

使用场景和示例：
场景 1: 高并发图像下载

python
# 高速网络环境
threads=50  # 大量并发下载小图片

# 普通网络环境
threads=20  # 平衡并发数和网络负载

# 慢速网络或服务器限制
threads=5   # 避免被服务器封禁
场景 2: 根据图片大小调整

python
# 小图片（<100KB）
threads=30  # 可以高并发

# 中等图片（100KB-1MB）
threads=15  # 中等并发

# 大图片（>1MB）
threads=8   # 低并发，避免带宽竞争
场景 3: 目标服务器限制

python
# 对友好服务器（如 HuggingFace）
threads=20  # 正常并发

# 对限制严格的服务器
threads=5   # 保守并发，避免429错误

# 本地服务器或内网
threads=50  # 可以很高并发
4. output_dir - 输出目录
类型: str
默认值: 'output/parquet_images'

使用场景和示例：
场景 1: 基础目录结构

python
# 默认结构
output_dir='output/parquet_images'
# 生成: output/parquet_images/filename/{images}

# 自定义目录
output_dir='/data/downloaded_images'
# 生成: /data/downloaded_images/filename/{images}
场景 2: 项目组织

python
# 按项目组织
output_dir='projects/project_a/images'

# 按日期组织
from datetime import datetime
date_str = datetime.now().strftime("%Y%m%d")
output_dir=f'downloads/{date_str}'

# 按数据集组织
output_dir='datasets/coco/train2017'
场景 3: 多用户环境

python
# 用户隔离
import getpass
user = getpass.getuser()
output_dir=f'/shared/storage/{user}/downloads'

# 权限控制
output_dir='/var/www/html/images'  # Web可访问
5. retry_num - 重试次数
类型: int
默认值: 3

使用场景和示例：
场景 1: 网络稳定性考虑

python
# 稳定网络环境
retry_num=2   # 快速失败

# 不稳定网络
retry_num=5   # 多次重试

# 非常差的网络
retry_num=10  # 最大耐心
场景 2: 服务器可靠性

python
# 可靠服务器（如AWS S3）
retry_num=3   # 标准重试

# 不稳定服务器
retry_num=8   # 更多重试机会

# 测试环境
retry_num=1   # 快速调试
场景 3: 关键数据下载

python
# 非关键数据
retry_num=2   # 可以接受一些失败

# 重要数据
retry_num=6   # 尽量保证完整

# 关键任务数据
retry_num=15  # 必须完成
6. cache_dir - 缓存目录
类型: str
默认值: 'output/parquet_cache'

使用场景和示例：
场景 1: 缓存管理

python
# 默认缓存
cache_dir='output/parquet_cache'

# 系统缓存目录
cache_dir='/tmp/parquet_cache'  # 临时存储

# 持久化缓存
cache_dir='/home/user/.cache/parquet_downloader'
场景 2: 空间优化

python
# SSD缓存（快速）
cache_dir='/ssd/cache/parquet'

# HDD缓存（大容量）
cache_dir='/hdd/cache/parquet'

# 内存文件系统（极速）
cache_dir='/dev/shm/parquet_cache'
场景 3: 多项目隔离

python
# 按项目隔离
cache_dir='cache/project_a'

# 按用户隔离
cache_dir=f'/cache/{getpass.getuser()}'

# 版本化缓存
cache_dir='cache/v2'  # 版本更新时清理
完整调用示例
示例 1: 基础使用
python
# 单个文件下载
results = marscore.downloader.recap(
    urls="https://example.com/data.parquet",
    process=1,
    threads=10,
    output_dir='./downloaded_images',
    retry_num=3,
    cache_dir='./cache'
)
示例 2: 大规模批量下载
python
# 批量下载100个文件
urls = [f"https://huggingface.co/dataset/train-{i:05d}.parquet" for i in range(100)]

results = marscore.downloader.recap(
    urls=urls,
    process=10,      # 10个进程并行
    threads=20,      # 每个文件20个线程
    output_dir='/data/images',
    retry_num=5,     # 网络不稳定，增加重试
    cache_dir='/data/cache'
)
示例 3: 资源受限环境
python
# 低配置机器
results = marscore.downloader.recap(
    urls=local_parquet_files,
    process=2,       # 只使用2个核心
    threads=5,       # 低并发避免内存溢出
    output_dir='./output',
    retry_num=10,    # 网络差，多次重试
    cache_dir='./temp_cache'
)
示例 4: 高性能服务器
python
# 高配置服务器
results = marscore.downloader.recap(
    urls=remote_urls,
    process=16,      # 使用16个核心
    threads=30,      # 高并发下载
    output_dir='/ssd/images',
    retry_num=3,     # 网络好，快速失败
    cache_dir='/ssd/cache'  # SSD加速
)
示例 5: 生产环境配置
python
import os

# 自适应配置
urls = get_parquet_urls_from_config()
cpu_count = os.cpu_count()

results = marscore.downloader.recap(
    urls=urls,
    process=min(len(urls), cpu_count - 2),  # 留出2个核心
    threads=15,                             # 平衡值
    output_dir=os.getenv('OUTPUT_DIR', '/data/output'),
    retry_num=int(os.getenv('RETRY_NUM', 5)),
    cache_dir=os.getenv('CACHE_DIR', '/cache')
)
高级特性
断点续传
自动保存下载进度

支持进程中断后恢复

7天内进度数据有效

进度监控
实时显示每个文件的下载进度

速度、剩余时间估算

详细的错误信息显示

智能重试
网络错误自动重试

服务器限制规避

指数退避策略

缓存管理
Parquet 文件本地缓存

避免重复下载

支持本地文件直接处理

```