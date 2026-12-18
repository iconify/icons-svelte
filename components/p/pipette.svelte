<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywwqywbqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywwqywbqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pipette" {...props}></Icon>
