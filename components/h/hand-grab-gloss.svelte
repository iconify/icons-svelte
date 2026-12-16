<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6o5ivwwz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c6o5ivwwz wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-grab-gloss" {...props}></Icon>
