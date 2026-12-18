<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m2rkij0_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m2rkij0_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sound-effects" {...props}></Icon>
