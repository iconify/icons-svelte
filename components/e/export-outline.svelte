<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c6ngufb1g.css';
import '../../css/u/uwtbwz93c.css';
import '../../css/r/ribh7rbmo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c6ngufb1g"/><path class="uwtbwz93c"/><path class="ribh7rbmo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-outline" {...props}></Icon>
