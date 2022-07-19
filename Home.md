New session:

- github.com/jfyne/live/http.go
- calls `func (h *HttpEngine) serveWS(ctx context.Context, w http.ResponseWriter, r *http.Request)`
- calls `func (h *HttpEngine) _serveWS(ctx context.Context, r *http.Request, session Session, c *websocket.Conn)`
