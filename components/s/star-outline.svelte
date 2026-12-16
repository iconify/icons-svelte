<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwskqcc7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="qwskqcc7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:star-outline" {...props}></Icon>
