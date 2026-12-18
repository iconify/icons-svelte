<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l05aanmlu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l05aanmlu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-alert" {...props}></Icon>
