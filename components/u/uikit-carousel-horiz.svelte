<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7n9-_b1p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7n9-_b1p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-carousel-horiz" {...props}></Icon>
