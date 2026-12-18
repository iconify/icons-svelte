<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b6f24xbuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<circle class="b6f24xbuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:circle" {...props}></Icon>
