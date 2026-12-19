<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dubwqnbfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dubwqnbfq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scissors-horiz" {...props}></Icon>
