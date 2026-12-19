<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zbzlxvx5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbzlxvx5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-double-horiz-lines" {...props}></Icon>
