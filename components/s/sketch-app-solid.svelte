<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gj3g5vmop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gj3g5vmop"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:sketch-app-solid" {...props}></Icon>
