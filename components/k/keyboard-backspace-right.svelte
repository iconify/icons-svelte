<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfoa3oseb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfoa3oseb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:keyboard-backspace-right" {...props}></Icon>
