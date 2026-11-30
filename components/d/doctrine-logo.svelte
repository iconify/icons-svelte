<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bgl8jxbwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bgl8jxbwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:doctrine-logo" {...props}></Icon>
