<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fad2-fb2c.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/x/xyokvnbws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fad2-fb2c"/><path class="f8yvg6fch"/><path class="xyokvnbws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:nl-1x1" {...props}></Icon>
