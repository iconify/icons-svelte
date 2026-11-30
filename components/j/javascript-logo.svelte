<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sp1yez6of.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sp1yez6of"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:javascript-logo" {...props}></Icon>
