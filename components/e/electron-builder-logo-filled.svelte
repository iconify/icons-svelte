<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jsg6hiv_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jsg6hiv_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:electron-builder-logo-filled" {...props}></Icon>
