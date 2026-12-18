<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l16hze84j.css';
import '../../css/y/yx-m5ccfb.css';
import '../../css/v/v__bkp4wh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l16hze84j"/><path class="yx-m5ccfb"/><path class="v__bkp4wh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cards-text-2" {...props}></Icon>
