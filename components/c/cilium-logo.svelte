<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fru7y1b3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fru7y1b3d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cilium-logo" {...props}></Icon>
