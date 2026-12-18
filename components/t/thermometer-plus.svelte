<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2yr6g8jv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2yr6g8jv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:thermometer-plus" {...props}></Icon>
