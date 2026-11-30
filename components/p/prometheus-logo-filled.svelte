<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4hbfxbwb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4hbfxbwb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:prometheus-logo-filled" {...props}></Icon>
