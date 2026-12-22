<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/kxl1pfb8d.css';
import '../../css/u/uljqjfb6e.css';
import '../../css/o/o9nmx3ttz.css';
import '../../css/a/awk7flb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="kxl1pfb8d"/><path class="uljqjfb6e"/><path class="o9nmx3ttz"/><path class="awk7flb8x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:expand" {...props}></Icon>
