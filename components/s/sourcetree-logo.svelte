<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_7_rbc9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_7_rbc9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sourcetree-logo" {...props}></Icon>
