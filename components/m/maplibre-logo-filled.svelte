<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g0u6fp5wr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g0u6fp5wr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:maplibre-logo-filled" {...props}></Icon>
