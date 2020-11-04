These tweaks have not been fully implemented to be automated with `js_tweaker` and `fixes.txt`

### Increasing HOME Grid scrolling performance

need to work on improving performance of the `e.prototype.OnScroll` function

and the `ComputeLayout` function

```javascript
e.prototype.OnScroll = function(e) {
	var t, n;
	this.props.maxRows < 2 || (t = this.m_elGrid.current.getBoundingClientRect(),
	n = Math.abs(t.top - this.m_fLastScrollTop),
	this.props.childHeight * this.props.scaleGridItems / 8 < n && (this.m_fLastScrollTop = t.top,
	t.top < window.innerHeight && 0 < t.bottom && this.ComputeLayout()))
}
```

```javascript
e.prototype.ComputeLayout = function() {
	var e = this.fScaledPaddedChildWidth,
		t = this.fScaledPaddedChildHeight,
		n = this.m_elGrid.current.getBoundingClientRect(),
		r = n.width - this.props.paddingLeft - this.props.paddingRight,
		i = Math.max(1, Math.min(this.props.childElements.length, Math.floor((r + this.props.gridColumnGap) / e))),
		o = Math.ceil(this.props.childElements.length / i),
		a = Math.max(0, 0 - n.top),
		s = Math.max(0, Math.min(this.props.childElements.length, Math.round(a / t * i))),
		c = Math.max(0, window.innerHeight - n.top),
		l = Math.max(0, Math.min(this.props.childElements.length, Math.round(c / t * i))),
		p = Math.max(0, s - i * this.props.renderOutsideRows),
		u = Math.min(this.props.childElements.length, l + i * this.props.renderOutsideRows - 1),
		d = Math.floor(p / i),
		m = Math.floor(u / i);
	d == this.state.iFirstRenderableRow && o == this.state.iRows && m == this.state.iLastRenderableRow && p == this.state.iFirstRenderableChild && u == this.state.iLastRenderableChild && i == this.state.iItemsPerRow || this.setState({
		iFirstRenderableRow: d,
		iRows: o,
		iLastRenderableRow: m,
		iFirstRenderableChild: p,
		iLastRenderableChild: u,
		iItemsPerRow: i
	});
	var h = void 0 !== this.props.maxRows ? Math.min(this.props.childElements.length, i * this.props.maxRows) : this.props.childElements.length;
	h != this.m_nItemsDisplayed && (this.m_nItemsDisplayed = h)
}
```

### Extra context menu items



### Stop reloading the Home page when going to Downloads and back to Library

testing in `libraries.js`, commenting out:

`t[W]||c.Component.prototype.forceUpdate.call(t),`

Effect: What loads?:

Loads: Main page, Recent Games, Play Next, What's New Shelf

Doesn't Load: All Games Shelf grid (however the sort dropdown does reload the grid), Individual game pages

Can still run games from the Left Sidebar via click



### Something about getting the Custom Logo Position

```javascript
e.prototype.FetchCustomLogoPosition = function() {
	return Object(j.b)(this, void 0, void 0, function() {
		var t = this;
		return Object(j.e)(this, function(e) {
			return this.m_disposer && this.m_disposer(), this.m_disposer = Object(C.autorun)(function() {
				var e = Go.GetCustomLogoPosition(t.props.overview);
				Object(C.runInAction)(function() {
					e ? t.setState({
						customLogoPosition: e
					}) : t.setState({
						customLogoPosition: void 0
					})
				})
			}), [2]
		})
	})
}
```