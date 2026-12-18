<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jhfxawbxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jhfxawbxu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:semicircle" {...props}></Icon>
