<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mz4rcmb4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mz4rcmb4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:biome-logo" {...props}></Icon>
