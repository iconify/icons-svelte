<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/if7zumwgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="if7zumwgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-question" {...props}></Icon>
