<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7up3wbkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7up3wbkf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:badge-help-gloss" {...props}></Icon>
