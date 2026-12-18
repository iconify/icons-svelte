<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rvet2_0nb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rvet2_0nb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:settings-01-solid" {...props}></Icon>
