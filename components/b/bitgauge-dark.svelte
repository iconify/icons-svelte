<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tds-bbbvk.css';
import '../../css/t/tist5tbih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tds-bbbvk"/><path class="tist5tbih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:bitgauge-dark" {...props}></Icon>
