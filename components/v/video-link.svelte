<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w159-wbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w159-wbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:video-link" {...props}></Icon>
