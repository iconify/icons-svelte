<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u86_1ab5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u86_1ab5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tent" {...props}></Icon>
