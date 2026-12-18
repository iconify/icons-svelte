<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xw_ag4bzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xw_ag4bzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:signature-x" {...props}></Icon>
