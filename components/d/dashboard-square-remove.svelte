<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jae4vmbrl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jae4vmbrl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:dashboard-square-remove" {...props}></Icon>
