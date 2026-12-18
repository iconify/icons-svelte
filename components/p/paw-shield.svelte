<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yrus4kpdb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yrus4kpdb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paw-shield" {...props}></Icon>
