<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pv2i3589l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pv2i3589l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:ollama-solid" {...props}></Icon>
