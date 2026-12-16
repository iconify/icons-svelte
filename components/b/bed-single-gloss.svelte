<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t81acgyar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t81acgyar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bed-single-gloss" {...props}></Icon>
