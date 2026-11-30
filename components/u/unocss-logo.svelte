<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9x2wccrd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9x2wccrd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unocss-logo" {...props}></Icon>
