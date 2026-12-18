<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2en24b4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2en24b4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:upload-check" {...props}></Icon>
