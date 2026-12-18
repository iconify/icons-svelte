<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ep4ywi0oe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ep4ywi0oe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dribbble" {...props}></Icon>
