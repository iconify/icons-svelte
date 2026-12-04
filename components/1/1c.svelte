<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e3jgc-vnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e3jgc-vnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:1c" {...props}></Icon>
