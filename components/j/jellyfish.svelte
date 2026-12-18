<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m6vdg_ryr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m6vdg_ryr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jellyfish" {...props}></Icon>
