<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d5wu1xb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d5wu1xb6l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:carabiner" {...props}></Icon>
