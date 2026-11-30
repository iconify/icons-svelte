<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7cq904py.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m7cq904py"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openlayers-logo-filled" {...props}></Icon>
