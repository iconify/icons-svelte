<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/ha6df8exi.css';
import '../../css/f/f_c-p6ncs.css';
import '../../css/i/i_t8pvbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ha6df8exi"/><path class="f_c-p6ncs"/><path class="i_t8pvbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:backward-item-outline" {...props}></Icon>
