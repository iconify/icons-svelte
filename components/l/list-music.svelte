<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v2xphe02q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v2xphe02q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-music" {...props}></Icon>
