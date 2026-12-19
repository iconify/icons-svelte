<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wvo7txbkg.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/r/ruxklj_0d.css';
import '../../css/p/p4dnzpbmh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wvo7txbkg"/><g class="n52mgrb1s"><path class="ruxklj_0d"/><path class="p4dnzpbmh"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:close-circle-twotone" {...props}></Icon>
