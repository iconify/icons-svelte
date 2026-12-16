<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmlg4-bgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zmlg4-bgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:caravan-gloss" {...props}></Icon>
