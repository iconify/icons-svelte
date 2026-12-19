<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl9kxgb0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl9kxgb0q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-corner-arrow-up-right" {...props}></Icon>
