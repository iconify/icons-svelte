<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l6tglk2jt.css';
import '../../css/x/xvbjhr8df.css';
import '../../css/q/qy6ff7tby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l6tglk2jt"/><path class="xvbjhr8df"/><path class="qy6ff7tby"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:slider-vertical" {...props}></Icon>
