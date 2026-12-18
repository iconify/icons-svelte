<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivcaf660y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivcaf660y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-spread" {...props}></Icon>
