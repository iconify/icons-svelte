<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ibv4iro3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":12,"height":20};
const content = `<path clip-rule="evenodd" class="ibv4iro3w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:twingate-dark" {...props}></Icon>
