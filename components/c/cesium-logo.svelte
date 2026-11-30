<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fl5p3mb1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fl5p3mb1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cesium-logo" {...props}></Icon>
