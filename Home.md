2017-08-16
问题："concurrent hash writes error" panic
调用栈已经知道看到了panic 的地方
h.ctx.Writer.Header().Set("Content-Type", ContentTypeJSON),这个是调用类似于标准库里的代码哦，查看具体实现，源码看起：
func (h MIMEHeader) Set(key, value string) {
     h[CanonicalMIMEHeaderKey(key)] = []string{value}
}确实在写一map变量，那就是同时写了这个map 罗，首先构造同时调用的条件：
for i:=0;i<3;i++{
    go func(){
       h.ctx.Writer.Header().Set("Content-Type", ContentTypeJSON)
    }()
}
非常幸运，果然出了panic错误。好，代码改回来代码，来模拟实际使用场景。先将代码跑起来，然后在bash下执行如下命令：
[root@smsgw root]# for ((i=0; i<1000; ++i))  do "curl xxxxxxxxxxxx" done连续向可执行文件发了1000个请求，没有出panic，debug 看到:
func(c *conn) serve(ctx context.Context) {
c.remoteAddr = c.rwc.RemoteAddr().String()
defer func() {
if err := recover(); err != nil && err != ErrAbortHandler {
const size = 64 << 10
buf := make([]byte, size)
buf = buf[:runtime.Stack(buf, false)]
c.server.logf("http: panic serving %v: %v\n%s", c.remoteAddr, err, buf)
}
if !c.hijacked() {
c.close()
c.setState(c.rwc, StateClosed)
}
}()

if tlsConn, ok := c.rwc.(*tls.Conn); ok {
if d := c.server.ReadTimeout; d != 0 {
c.rwc.SetReadDeadline(time.Now().Add(d))
}
if d := c.server.WriteTimeout; d != 0 {
c.rwc.SetWriteDeadline(time.Now().Add(d))
}
if err := tlsConn.Handshake(); err != nil 
c.server.logf("http: TLS handshake error from %s: %v", c.rwc.RemoteAddr(), err)
return
}
c.tlsState = new(tls.ConnectionState)
*c.tlsState = tlsConn.ConnectionState()
if proto := c.tlsState.NegotiatedProtocol; validNPN(proto) {
if fn := c.server.TLSNextProto[proto]; fn != nil {
h := initNPNRequest{tlsConn, serverHandler{c.server}}
fn(c.server, tlsConn, h)
}
return
***

}
}

// HTTP/1.x from here on.

ctx, cancelCtx := context.WithCancel(ctx)
c.cancelCtx = cancelCtx
defer cancelCtx()

c.r = &connReader{conn: c}
c.bufr = newBufioReader(c.r)
c.bufw = newBufioWriterSize(checkConnErrorWriter{c}, 4<<10)

for {
w, err := c.readRequest(ctx)
if c.r.remain != c.server.initialReadLimitSize() {
// If we read any bytes off the wire, we're active.
c.setState(c.rwc, StateActive)
}
全在最后的for循环里串行执行，于是为在另一台机器上也执行上面那条bash语句，for循环，两个shell终端一起跑，发现这个server 会另建立一个connect，于是出现了并行的访问map变量了，于是就复线出了bug，于是在出bug 那句话前后加上锁，再跑bash 语句，跑了n次都没有出现同时写map 程序挂掉的问题了。

感觉加锁虽然没有复现问题了，但是仔细看看并没有解决根本问题。源代码
func (h *handler) handle(w http.ResponseWriter, r *http.Request, p handlers.Params) {
	recorder := Recorder{status: http.StatusOK, rw: w}
        //---------修改前------------//
	h.ctx.Params = p
	h.ctx.Writer = &recorder
	h.ctx.Request = r

	h.ctx.Writer.Header().Set("Content-Type", ContentTypeJSON)
        //----------修改前-----------//
        //----------修改后-----------//
	var ctx handlers.Context
	ctx.Params = p
	ctx.Writer = &recorder
	ctx.Request = r
	ctx.Lock = h.ctx.Lock
	ctx.Tasks = h.ctx.Tasks
	ctx.Config = h.ctx.Config
	ctx.BasePath = h.ctx.BasePath
	ctx.Writer.Header().Set("Content-Type", ContentTypeJSON)
        //----------修改后--------------//
	f := func() {
		defer func() {
			if r := recover(); r != nil {
				syslogger.Err(string(debug.Stack()))
                                //---------------修改前--------------------//
				h.ctx.Writer.WriteHeader(http.StatusInternalServerError)
                                //----------------修改前-------------------//
                                //----------------修改后--------------------//
				ctx.Writer.WriteHeader(http.StatusInternalServerError)
                                //----------------修改后---------------------//
			}
		}()
                //--------------修改前-------------------//
		h.handler(h.ctx)
                //---------------修改前-----------------//
                //---------------修改后------------------//
		h.handler(ctx)
                //-------------修改后--------------------//
	}

所以从上面代码看出，其实就是把一个不可重入的handle函数改为了可并行重入的函数，ok问题解决。