<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rgiw9_inu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rgiw9_inu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:ice-skate" {...props}></Icon>
