<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i4xwcubqr.css';
import '../../css/n/niml8ybas.css';
import '../../css/n/nyl-f0buq.css';
import '../../css/q/q8aqnrehc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i4xwcubqr"/><path class="niml8ybas"/><path class="nyl-f0buq"/><circle class="q8aqnrehc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:heart-lock" {...props}></Icon>
