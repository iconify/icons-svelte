<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yuv08-baz.css';
import '../../css/f/f70tqqb_s.css';
import '../../css/s/syj0bwq2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yuv08-baz"/><rect class="f70tqqb_s"/><path class="syj0bwq2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:integration" {...props}></Icon>
