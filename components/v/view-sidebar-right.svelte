<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tiw44op1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tiw44op1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:view-sidebar-right" {...props}></Icon>
