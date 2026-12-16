<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/e/e8whcnb6r.css';
import '../../css/z/zx65dcs-s.css';
import '../../css/x/xz1rsccmp.css';
import '../../css/c/c4-ew9byf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="e8whcnb6r wm-shadow"/><path class="wm-shadow zx65dcs-s"/><path class="xz1rsccmp"/><path class="c4-ew9byf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:bring-to-front" {...props}></Icon>
