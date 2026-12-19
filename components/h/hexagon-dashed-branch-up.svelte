<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mw8vkk3lr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mw8vkk3lr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-dashed-branch-up" {...props}></Icon>
