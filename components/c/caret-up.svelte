<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iq5k6u9li.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iq5k6u9li"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:caret-up" {...props}></Icon>
