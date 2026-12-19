<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnmy3ubve.css';
import '../../css/q/qk5q1is5o.css';
import '../../css/d/dv6re0b-t.css';
import '../../css/f/f0jxnpbln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnmy3ubve"/><path class="qk5q1is5o"/><path class="dv6re0b-t"/><path class="f0jxnpbln"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:add-square-broken" {...props}></Icon>
