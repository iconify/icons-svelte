<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xd1n2u3yu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="xd1n2u3yu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tall-eaved-gabled-building-with-door-and-scalene-triangle-outline" {...props}></Icon>
