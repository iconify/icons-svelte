<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zn1sa2lxi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zn1sa2lxi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spine" {...props}></Icon>
