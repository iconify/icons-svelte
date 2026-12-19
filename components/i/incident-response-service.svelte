<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fv2m6x30b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fv2m6x30b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:incident-response-service" {...props}></Icon>
