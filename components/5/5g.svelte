<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_csnk1uo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y_csnk1uo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:5g" {...props}></Icon>
