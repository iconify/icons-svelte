<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cf3-lcbpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cf3-lcbpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pill-x" {...props}></Icon>
