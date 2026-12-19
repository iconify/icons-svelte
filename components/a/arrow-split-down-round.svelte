<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ebhy0pb7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ebhy0pb7w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-split-down-round" {...props}></Icon>
