<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_vprfbfo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_vprfbfo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pine-script-logo-filled" {...props}></Icon>
