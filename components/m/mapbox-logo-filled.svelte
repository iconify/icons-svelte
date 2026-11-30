<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4gsc5boz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4gsc5boz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mapbox-logo-filled" {...props}></Icon>
