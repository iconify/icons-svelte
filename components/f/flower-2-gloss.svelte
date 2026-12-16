<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqxta68nv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqxta68nv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flower-2-gloss" {...props}></Icon>
