<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ade9k6ceg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ade9k6ceg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:inkdrop-logo" {...props}></Icon>
