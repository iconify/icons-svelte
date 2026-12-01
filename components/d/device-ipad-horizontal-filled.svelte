<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ep6lsab-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ep6lsab-i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-ipad-horizontal-filled" {...props}></Icon>
