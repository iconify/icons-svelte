<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nwe9vrbfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nwe9vrbfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:radius" {...props}></Icon>
