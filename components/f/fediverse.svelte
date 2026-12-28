<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ard-ghc7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ard-ghc7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:fediverse" {...props}></Icon>
