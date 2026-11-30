<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jdx9vxbhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jdx9vxbhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:filter" {...props}></Icon>
