<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fux8mk2lv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fux8mk2lv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:graph-path-filled" {...props}></Icon>
