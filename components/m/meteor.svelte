<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z8joibcce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z8joibcce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:meteor" {...props}></Icon>
