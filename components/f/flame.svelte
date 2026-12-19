<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bor646bcz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bor646bcz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flame" {...props}></Icon>
