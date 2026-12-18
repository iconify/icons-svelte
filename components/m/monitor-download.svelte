<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gcx49cb_n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gcx49cb_n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:monitor-download" {...props}></Icon>
