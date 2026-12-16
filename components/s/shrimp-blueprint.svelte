<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/m/mpgrsdwrf.css';
import '../../css/d/dk4za7bzt.css';
import '../../css/e/e7zlu98jx.css';
import '../../css/m/mhdladjik.css';
import '../../css/c/cedyml3uh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="mpgrsdwrf wm-deco"/><path class="dk4za7bzt wm-deco"/><path class="e7zlu98jx wm-k"/><path class="mhdladjik wm-a"/><circle class="cedyml3uh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shrimp-blueprint" {...props}></Icon>
