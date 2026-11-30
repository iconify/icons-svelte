<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5x7hd7sp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k5x7hd7sp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:squiggle" {...props}></Icon>
