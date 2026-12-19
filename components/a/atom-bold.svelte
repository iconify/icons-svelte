<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fku3ywbry.css';
import '../../css/x/xh_05fbni.css';
import '../../css/m/mb2g1pauv.css';
import '../../css/x/x4cifiayq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fku3ywbry"/><path class="xh_05fbni"/><path class="mb2g1pauv"/><path class="x4cifiayq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:atom-bold" {...props}></Icon>
