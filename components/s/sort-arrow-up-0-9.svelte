<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ucke66bnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ucke66bnx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-up-0-9" {...props}></Icon>
