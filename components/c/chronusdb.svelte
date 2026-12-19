<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-yv41qjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-yv41qjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chronusdb" {...props}></Icon>
