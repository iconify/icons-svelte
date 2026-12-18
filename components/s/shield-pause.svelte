<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/godk8tfct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="godk8tfct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shield-pause" {...props}></Icon>
