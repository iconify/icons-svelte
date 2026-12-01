<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/roql1_bli.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="roql1_bli"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-sad-squint-filled" {...props}></Icon>
