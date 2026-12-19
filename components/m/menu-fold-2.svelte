<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxkewxfek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxkewxfek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-fold-2" {...props}></Icon>
