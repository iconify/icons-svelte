<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v7571g0pe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v7571g0pe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scalar-logo" {...props}></Icon>
