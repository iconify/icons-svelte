<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lzc173bzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lzc173bzo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sqlite-logo" {...props}></Icon>
