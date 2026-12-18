<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kuyca0bfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kuyca0bfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-filled" {...props}></Icon>
