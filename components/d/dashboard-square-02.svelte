<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u1ehsabln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u1ehsabln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:dashboard-square-02" {...props}></Icon>
