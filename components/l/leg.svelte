<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mebxz5beh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mebxz5beh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:leg" {...props}></Icon>
