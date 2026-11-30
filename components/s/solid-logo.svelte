<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ayu6s4bcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ayu6s4bcj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:solid-logo" {...props}></Icon>
