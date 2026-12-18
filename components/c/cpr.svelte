<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g11dl_v0i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g11dl_v0i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cpr" {...props}></Icon>
