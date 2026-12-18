<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fk8uaob-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fk8uaob-w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:star-four" {...props}></Icon>
