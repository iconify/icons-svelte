<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqm3b_2-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqm3b_2-p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:upload-lock" {...props}></Icon>
