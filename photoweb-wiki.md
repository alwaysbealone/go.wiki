1.http.Request.FormFile(string) (multipart.File,*multipart.FileHeader,error): 上传文件.
type File interface {
    io.Reader
    io.ReaderAt
    io.Seeker
    io.Closer
}
type FileHeader struct {
    Filename    string
    Header      textproto.MIMEHeader
    Size        int64
    content     []byte
    tmpfile     string
}

2.os.Create(string): 创建文件。

3.ioutil.TempFile(dir, pattern string) (f *os.File, err error):创建临时文件。TempFile在目录dir中创建一个临时文件，打开该文件进行读写，然后返回生成的os.File。临时文件名为partten+随机数字字符串。

4.io.Copy(dst Writer, src Reader)(written int64, err error): 将src的内容拷贝到dst中，并返回拷贝的字节数。

5.http.Redirect(ResponseWriter, *Request, url string, code int)：重定向，根据url答复请求。即根据条件跳转页面。

6.http.Request.FormValue(key string)string: 查询并返回表单中第一个名字为key的内容。

7.http.ResponseWriter.Header().Set(key, value string): 将value设置为key的内容，即key：value。

8.http.ServeFile(ResponseWriter, *Request, name string): 将路径下的文件从磁盘中读取并作为服务端的返回信息输出给客户端。

9.os.Stat(path string)(FileInfo, error): 获取该路径下文件的信息。
type FileInfo interface {
    Name() string
    Size() int64
    Mode() FileMode
    ModTime() time.Time
    IsDir() bool
	Sys() interface{}
}

10.os.IsExist(error)bool：文件是否已存在。

11.ioutil.ReadDir(dirname string) ([]os.FileInfo, error)：读取目录并返回排好序的文件以及子目录名。

12.template.ParseFiles(filenames ...string) (*Template, error): 读取并解析HTML文件，生成HTML模板，返回一个*template.Template值。
注：（1）返回的模板==第一个文件的名称和内容；
    （2）当同时解析多个在不同目录中具有相同的filename的文件时，显示结果为最后一个文件。

13.template.Template.Execute(wr io.Writer, data interface{}) error：Execute根据模板语法来执行模板的渲染，并将渲染结果作为HTTP的返回数据输出到网页。

14.path.Ext(path string) string: 获取路径文件的扩展名（例：.exe、.html）。

15.template.Must(t *Template, err error) *Template：检测这个模板，如果有错，直接崩溃。你可以找到问题并解决，而不需要再判断是否有错误，再进行提示操作等。

16.http.ServeMux：默认路由表结构体。
