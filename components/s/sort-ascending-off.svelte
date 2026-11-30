<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gkg5-5b5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gkg5-5b5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:sort-ascending-off" {...props}></Icon>
