<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shtrqob8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="shtrqob8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shortcut-logo" {...props}></Icon>
