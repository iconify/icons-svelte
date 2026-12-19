<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/e/e6r2ovt3w.css';
import '../../css/x/xzu1g7j1m.css';
import '../../css/p/pjw5klbkg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><g class="n52mgrb1s"><path class="e6r2ovt3w"/><path class="xzu1g7j1m"/><path class="pjw5klbkg"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receive-square-twotone" {...props}></Icon>
