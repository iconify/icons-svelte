<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kyrw4zbnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kyrw4zbnx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-annoyed-filled" {...props}></Icon>
