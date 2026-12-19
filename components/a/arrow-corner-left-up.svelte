<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ps6-fvb4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ps6-fvb4o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-left-up" {...props}></Icon>
