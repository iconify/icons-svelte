<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/k/kzfgoxbwe.css';
import '../../css/f/fc05a-b1a.css';
import '../../css/x/xmxgg-c-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="kzfgoxbwe"/><path class="fc05a-b1a"/><path class="xmxgg-c-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-square-twotone" {...props}></Icon>
