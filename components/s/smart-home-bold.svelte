<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e041-hbuh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e041-hbuh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:smart-home-bold" {...props}></Icon>
