<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bhq16cvzg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="bhq16cvzg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:rook-wordmark" {...props}></Icon>
