<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-d1gxbbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-d1gxbbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hierarchy-square-3-bold" {...props}></Icon>
