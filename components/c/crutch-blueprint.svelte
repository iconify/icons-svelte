<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/l/lh7kn7bkc.css';
import '../../css/e/e1c43v1yu.css';
import '../../css/i/i4auybbai.css';
import '../../css/w/wkkclytou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="lh7kn7bkc wm-deco"/><path class="e1c43v1yu wm-deco"/><path class="i4auybbai wm-deco"/><path class="wkkclytou wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:crutch-blueprint" {...props}></Icon>
