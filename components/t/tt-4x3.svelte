<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/ddy16q74c.css';
import '../../css/q/q-b8lfbcq.css';
import '../../css/x/x2_ep4-qc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="ddy16q74c"/><path class="q-b8lfbcq"/><path class="x2_ep4-qc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:tt-4x3" {...props}></Icon>
