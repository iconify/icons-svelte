<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zbj-5lb9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbj-5lb9k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:quarto-logo-filled" {...props}></Icon>
