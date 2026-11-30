<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwhrp88gi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jwhrp88gi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chevron-down" {...props}></Icon>
