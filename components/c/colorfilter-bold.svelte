<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mirw1lbyi.css';
import '../../css/p/pb_gkvb_t.css';
import '../../css/o/osay2ob1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mirw1lbyi"/><path class="pb_gkvb_t"/><path class="osay2ob1t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:colorfilter-bold" {...props}></Icon>
