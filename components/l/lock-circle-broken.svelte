<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d159q5bai.css';
import '../../css/d/dgs0-b2wx.css';
import '../../css/d/dhwtfiv-w.css';
import '../../css/d/d-r9l4d2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d159q5bai"/><path class="dgs0-b2wx"/><path class="dhwtfiv-w"/><path class="d-r9l4d2j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:lock-circle-broken" {...props}></Icon>
