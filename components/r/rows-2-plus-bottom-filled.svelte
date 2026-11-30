<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqt1zlicz.css';
import '../../css/u/u9lkcvp8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqt1zlicz"/><path class="u9lkcvp8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:rows-2-plus-bottom-filled" {...props}></Icon>
