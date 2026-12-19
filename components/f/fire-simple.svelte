<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cx0e5abxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cx0e5abxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:fire-simple" {...props}></Icon>
