<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ljom0lb4w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ljom0lb4w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-gap-right-dot" {...props}></Icon>
