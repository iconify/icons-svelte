<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iptc9_bmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iptc9_bmn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-double-down" {...props}></Icon>
