<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oox1wtjee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oox1wtjee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:book-heart-gloss" {...props}></Icon>
