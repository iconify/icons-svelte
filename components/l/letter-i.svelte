<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cisefi82e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cisefi82e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-i" {...props}></Icon>
