<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozb1e9b5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ozb1e9b5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-insert-row-after" {...props}></Icon>
