<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1f1x1btr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1f1x1btr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:dashboard-circle-settings" {...props}></Icon>
