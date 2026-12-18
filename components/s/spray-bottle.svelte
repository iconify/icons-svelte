<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fbk2lkvkr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fbk2lkvkr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spray-bottle" {...props}></Icon>
