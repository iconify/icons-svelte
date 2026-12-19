<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xi8p5bqmt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xi8p5bqmt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airplay-audio" {...props}></Icon>
