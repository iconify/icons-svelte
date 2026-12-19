<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abb0obb5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abb0obb5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drop-shadow-down-right" {...props}></Icon>
