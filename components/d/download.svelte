<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ucl0xbbjf.css';
import '../../css/e/ebfhc3bac.css';
import '../../css/h/hodyelmpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ucl0xbbjf"/><path class="ebfhc3bac"/><path class="hodyelmpx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:download" {...props}></Icon>
