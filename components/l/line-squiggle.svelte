<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pr6b_wyxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pr6b_wyxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:line-squiggle" {...props}></Icon>
