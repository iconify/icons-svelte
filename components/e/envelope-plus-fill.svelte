<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/id-0ax9uo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="id-0ax9uo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:envelope-plus-fill" {...props}></Icon>
