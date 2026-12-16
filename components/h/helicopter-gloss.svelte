<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6e7qm-_h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c6e7qm-_h wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:helicopter-gloss" {...props}></Icon>
