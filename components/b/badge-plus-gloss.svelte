<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hud439bqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hud439bqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:badge-plus-gloss" {...props}></Icon>
