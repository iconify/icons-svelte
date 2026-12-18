<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qq3_d0brf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qq3_d0brf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fracture" {...props}></Icon>
