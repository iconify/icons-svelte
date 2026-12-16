<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d5ii7vb5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d5ii7vb5h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:square-play-gloss" {...props}></Icon>
