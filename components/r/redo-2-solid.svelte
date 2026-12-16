<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i80uakbhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i80uakbhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:redo-2-solid" {...props}></Icon>
