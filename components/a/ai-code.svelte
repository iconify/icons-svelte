<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nip06c-bo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nip06c-bo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ai-code" {...props}></Icon>
