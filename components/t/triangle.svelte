<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/on4yirbll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="on4yirbll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:triangle" {...props}></Icon>
