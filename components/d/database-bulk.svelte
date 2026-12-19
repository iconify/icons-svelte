<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/v3c5deb_s.css';
import '../../css/e/e_7-2bcjn.css';
import '../../css/m/mc85urbad.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v3c5deb_s"/><path class="e_7-2bcjn"/><path class="mc85urbad"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:database-bulk" {...props}></Icon>
