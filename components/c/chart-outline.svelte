<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/do550rbom.css';
import '../../css/i/iw28ve5ty.css';
import '../../css/c/cti53mcuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="do550rbom"/><path class="iw28ve5ty"/><path class="cti53mcuw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-outline" {...props}></Icon>
