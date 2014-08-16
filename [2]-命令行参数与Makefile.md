这一篇是一头一尾的故事，善始善终，龙头豹尾。

## 命令行参数

题库里有数十道题目，我不希望针对每一个题目写一个`main`文件。我希望的是写一个程序，能够根据我提供的不同题号，去做相应的解答。能够做这种活在`Python`里有`argparse.ArgumentParser()`、在`Perl`里有`Getopt::Long`，在`C`里可以主要用`getopt()`。 

当然因为我这里传入的参数其实有两层。第一层是专门选题号，第二层则是不同题号里可能需要不同的参数。有的题可能压根不需要输入输出文件，只打印在终端即可。所以`getopt()`更加适合处理第二层参数。

我参考lh3的[`seqtk`](https://github.com/lh3/seqtk/)来处理这两层命令行参数。

```
int main(int argc, char const *argv[])
{

	if (argc == 1) return usage();

	if (strcmp(argv[1], "02-0") == 0) {
//        fprintf(stderr, "%s 问题\n", argv[1]);
        ElementaryArithmetic();
    }
	else {
		fprintf(stderr, "找不到['%s']题，请确认是否存在于题库中或者等待我更新\n", argv[1]);
		return 1;
	}
	return 0;
}
```

