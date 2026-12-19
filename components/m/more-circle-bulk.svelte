<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ap2ilbblh.css';
import '../../css/m/mi1gi_bal.css';
import '../../css/n/nl9934biv.css';
import '../../css/y/y09-suyil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ap2ilbblh"/><path class="mi1gi_bal"/><path class="nl9934biv"/><path class="y09-suyil"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-circle-bulk" {...props}></Icon>
