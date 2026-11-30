<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gw_rscdxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gw_rscdxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:overleaf-logo" {...props}></Icon>
