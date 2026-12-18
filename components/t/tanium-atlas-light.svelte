<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kar1j9bbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="kar1j9bbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tanium-atlas-light" {...props}></Icon>
