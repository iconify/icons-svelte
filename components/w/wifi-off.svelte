<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n87gr3g_h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n87gr3g_h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:wifi-off" {...props}></Icon>
