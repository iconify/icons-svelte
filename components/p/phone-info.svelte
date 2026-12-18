<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i-j2mabku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-j2mabku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-info" {...props}></Icon>
