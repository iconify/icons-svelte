<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/meys4t5_i.css';
import '../../css/l/le5x9_efg.css';
import '../../css/x/xjcrc87ow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="meys4t5_i"/><path class="le5x9_efg"/><path class="xjcrc87ow"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:file-video" {...props}></Icon>
