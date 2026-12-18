<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/enu3bn16u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="enu3bn16u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:star-plus" {...props}></Icon>
