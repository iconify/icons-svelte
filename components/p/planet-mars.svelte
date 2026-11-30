<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gt1218axf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gt1218axf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-mars" {...props}></Icon>
